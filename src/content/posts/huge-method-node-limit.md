---
title: "关掉 DontCompileHugeMethods，大方法还是解释执行"
slug: huge-method-node-limit
date: 2026-11-22
category: "JIT 与编译器"
tags:
  - "JVM"
  - "JIT"
  - "编译器"
  - "排障"
summary: "关掉 DontCompileHugeMethods 后，24,639 字节的 mergeFrom 还是解释执行——PrintCompilation 报的是 out of nodes parsing method。字节码大小只是第一道门，C2 还有一张节点图的预算。把 MaxNodeLimit 从 8 万提到 24 万，稳态从 177,382 ns 降到 103,887 ns，代价是编译线程时间涨约 70 倍。"
---

一个开发环境的 Java 进程，热点方法里有个 24,639 字节的 `mergeFrom`。按常见做法加上 `-XX:-DontCompileHugeMethods`，以为它总该进 C2 了。采样一看，这个方法还是解释执行。

只好打开 `-XX:+PrintCompilation` 排查。日志里它连续报 `COMPILE SKIPPED: out of nodes parsing method`。

`DontCompileHugeMethods` 只放开了第一道门。它管的是字节码大小，决定方法能不能进编译队列。进了队列之后，C2 还要看它那张节点图有多大。节点数越过上限，一样编不出来。

把 `MaxNodeLimit` 从 80,000 提到 240,000，这条报错没了，稳态每次迭代从 177,382 ns 降到 103,887 ns。编译这个方法的线程时间从 149 ms（C1）涨到 10,482 ms（C2）。

常被放在一起讲的两个参数、一条报错，其实分属两个编译器。`too many stack slots used` 根本不归 C2 管，`NodeLimitFudgeFactor` 的作用方向也和常见说法相反。

## 一、JIT 是怎么把一个方法变成机器码的

方法刚启动时是解释执行。调用次数或循环回边够多，才被送进编译队列。

HotSpot 分两级编译。C1 快、优化少，产出 level 1 到 3 的代码。C2 慢、优化深，产出 level 4。`PrintCompilation` 每行标一个 level：1 到 3 是 C1，4 是 C2。开头那批 `COMPILE SKIPPED`，说的是 C2 不肯接手。

C2 接手后不照着字节码逐条翻译。它先把整个方法摊成一张图，叫 Ideal Graph，也叫 Sea of Nodes。运算、内存访问、分支、调用，都是图上的节点。节点之间的连线表示数据和控制依赖。举个例子，`a + b * c` 在图上至少是四个节点：两次加载、一次乘法、一次加法。方法里每多一条语句，图上就多几个节点。

然后在这张图上加工，主要阶段是：

| 阶段 | 做什么 | 节点数 |
| --- | --- | --- |
| 解析 | 字节码读成初始图 | 从零长出 |
| 内联 | 被调方法并进来，跨解析期与优化早期 | 明显变多 |
| 优化 | 全局优化、循环优化、死代码消除 | 有增有减 |
| 指令选择 | 节点映射成机器指令 | 换成另一套节点 |
| 寄存器分配 | 划分活跃区间，放不下的拆开 | 再涨一轮 |
| 生成机器码 | 写出 nmethod，进 CodeCache | 定型 |

![JIT 编译的六步，节点在解析、内联、寄存器分配三处膨胀](/media/posts/huge-method-node-limit/NodeLimit_JIT-374c0969.png)

节点数在三个地方涨：解析时长出来，内联时并进来，寄存器分配拆分活跃区间时再涨一轮。内联跨解析期和优化早期，单独列出来是因为它涨得最猛。方法越大、内联越深，这张图越大。

编译器必须给图设预算。预算就是节点数上限，`MaxNodeLimit` 默认 80,000。图上节点数越过预算，编译当场放弃，写进日志就是 `COMPILE SKIPPED`。

放弃可以发生在不同阶段。解析途中每条字节码前查一次，源码在 `parse2.cpp:1838`；指令选择之后还有一次（`compile.cpp:2912`，本负载没走到）；拆分活跃区间之后又查一次，在 `chaitin.cpp:556`。检查点不同，日志里的原因文字就不同。三条报错的差别从这儿来。

放弃的方法不会消失。它退回解释执行或低层级继续跑，热点还是热点，只是拿不到 C2 的机器码。热点方法可能一直停在低层级，来历就在这里。

## 二、三条报错，两个编译器

三条报错，各自从哪儿来：

| 报错 | 出自 | 源码位置 | 判断条件 |
| --- | --- | --- | --- |
| `out of nodes parsing method` | C2 | `parse2.cpp:1838` | `check_node_count(NodeLimitFudgeFactor * 5, ...)` |
| `out of nodes after split` | C2 | `chaitin.cpp:556` | `check_node_count(2 * NodeLimitFudgeFactor, ...)` |
| `too many stack slots used` | C1 | `c1_LinearScan.cpp:243` | `result > 2000`，硬编码 |

![三条报错分属两个编译器，C1 那条跟节点参数无关](/media/posts/huge-method-node-limit/NodeLimit_-ccf6634c.png)

C1 那条在 `LinearScan::allocate_spill_slot` 里。`result` 是新分配的 spill slot 编号，加上物理寄存器数和栈上参数个数。超过 2,000 就放弃编译。

它和节点上限没有关系。`MaxNodeLimit` 定义在 `c2_globals.hpp`，C1 的线性扫描寄存器分配器不读它。把节点上限调到 240,000，不会让 C1 多分配一个栈槽。

这条报错我也没能在测试机上触发。用 1,300 到 2,500 个同时活跃的局部变量或对象造出 38~59 KB 的方法，C1 都编译通过了。能确认的只有源码里的硬阈值和它所属的编译器，不给复现承诺。

`out of nodes after split` 同样没有出现在这批实验里。它位于 C2 拆分活跃区间之后，本负载总是在更早的 parse 阶段就被拦下。两条报错都真实存在，只是这次没走到。

## 三、先看这两个参数长什么样

`PrintFlagsFinal` 里直接能看到，不需要任何解锁参数：

```
bool DontCompileHugeMethods  = true    {product}
intx MaxNodeLimit            = 80000  {C2 product}
intx NodeLimitFudgeFactor    = 2000   {C2 product}
```

`C2 product` 意味着产品版 VM 上就能改。这一点和 `HugeMethodLimit` 不同，后者是 develop flag，产品版拒绝设置。

两个参数有联动约束。`NodeLimitFudgeFactor` 必须在 `MaxNodeLimit` 的 2% 到 40% 之间，源码里的判断是：

```cpp
if (value < MaxNodeLimit * 2 / 100 || value > MaxNodeLimit * 40 / 100) {
  JVMFlag::printError(verbose,
                      "NodeLimitFudgeFactor must be between 2%% and 40%% "
                      "of MaxNodeLimit (%zd)\n",
                      MaxNodeLimit);
}
```

只改一个会踩坑：

```
$ java -XX:MaxNodeLimit=240000 -version
NodeLimitFudgeFactor must be between 2% and 40% of MaxNodeLimit (240000)
Error: Could not create the Java Virtual Machine.

$ java -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -version
openjdk version "21.0.12"
```

240,000 配 8,000 是 3.33%，在允许区间内。默认的 80,000 配 2,000 是 2.5%。

## 四、FudgeFactor 是提前放弃的余量

常见说法是：fudge factor 给编译留了一段缓冲，差一点就能超出上限把活干完。

源码写的是反过来的。`compile.hpp:804` 里的判断：

```cpp
bool check_node_count(uint margin, const char* reason) {
  if (live_nodes() + margin > max_node_limit()) {
    record_method_not_compilable(reason);
    return true;
  }
  return false;
}
```

`margin` 加在活跃节点数上。margin 越大，加出来的和越容易超上限，编译放弃得越早。

parse 阶段传的 margin 是 `5 × fudge`，拆分之后是 `2 × fudge`。fudge 从 2,000 调到 16,000，`MaxNodeLimit` 保持 80,000，parse 阶段的 margin 就成了 `5 × 16,000 = 80,000`，判断成了 `live_nodes() + 80,000 > 80,000`。只要方法里有节点，这条就成立。

实测结果：

| 配置 | `out of nodes parsing method` 次数 |
| --- | ---: |
| 80,000 / 2,000 | 2 |
| 80,000 / 16,000 | **885** |

![同一个上限下，fudge 从 2,000 调到 16,000，放弃次数从 2 变 885](/media/posts/huge-method-node-limit/NodeLimit_fudge-de41db94.png)

后者几乎把所有方法的 C2 编译都拦掉了，稳态每次迭代 241,007 ns，比正常的 177,382 ns 慢 1.36 倍。

调大 fudge 还有一处副作用。`compile.cpp` 用 `live_nodes() + NodeLimitFudgeFactor < unique()` 判断要不要给存活节点重新编号。fudge 越大，重编号越难触发，节点 ID 只增不减；后面的寄存器分配按 `unique()` 开数组，ID 越高，编译期占的内存越多。

它本来是给编译器自己留的余量，调大等于把放弃线往前挪，不是往后挪。

## 五、节点数是第二道门

同一份 N=800 的 protobuf 负载，六个方法超过 8,000 字节，最大的 `mergeFrom` 有 24,639 字节。默认配置下，它们一个都不进编译队列，节点上限调多高都碰不到它们。

第一道门在 `DontCompileHugeMethods`：

```
-XX:-DontCompileHugeMethods
```

关掉开关之后才轮到节点数说话。单次 `PrintCompilation` 里的失败分布：

| 配置 | out of nodes | 其他 bailout |
| --- | ---: | --- |
| 默认 | 0 | 0，大方法没进队列 |
| 只关掉开关 | 2 | 3 条 C1 LIR 虚拟寄存器不足 |
| 关掉开关 + 240,000/8,000 | 0 | 3 条 C1 LIR 虚拟寄存器不足 |
| 80,000 + fudge 16,000 | 885 | 3 条 C1 LIR 虚拟寄存器不足 |

节点上限解决的是 `out of nodes`，解决不了 `out of virtual registers in LIR generator`。后者属于 C1 的 LIR 生成阶段，得从方法结构本身入手。

三道门各有各的参数，串在一条路上：字节码大小 → 活跃节点数 → 虚拟寄存器。只调最后那一个，前面的门照样挡着。

![字节码、节点数、虚拟寄存器，三道门各有各的参数](/media/posts/huge-method-node-limit/NodeLimit_-917c1ab6.png)

## 六、过了两道门拿到什么

四组配置，每组三轮拉丁方交错，绑单核、固定堆，编译稳定后再开表：

| 配置 | 稳态 ns/iter | jitlog 大方法编译 | codelist 里有 C2 版本的大方法 |
| --- | ---: | ---: | ---: |
| 默认 | 276,331.1 | 0 | 0 |
| 只关掉开关 | 177,382.1 | 16 | 5 |
| 关掉开关 + 240,000/8,000 | **103,886.7** | 14 | 6 |
| 80,000 + fudge 16,000 | 241,007.2 | 20 | 0 |

![节点上限那一步才拿到主要收益，fudge 调错反而更慢](/media/posts/huge-method-node-limit/NodeLimit_-0b0a960e.png)

只关掉开关，比默认快 1.56 倍。再抬节点上限，比只关掉开关又快 1.71 倍。相对默认，总共 2.66 倍。

六个大方法里，只关掉开关时有五个拿到 C2 版本，24,639 字节的 `mergeFrom` 只有 C1。节点上限放开后六个全齐，收益就来自这一个方法换了编译器。fudge 调错那组虽然也关掉了开关，却因为 C2 全线放弃，一个都没拿到，落在 241,007 ns。

**开表时机能把这个结论测反。** nodelim 组第一版只等编译日志连续 4 秒不增长就放行，测出 423,804、462,261、458,795 ns，比只关掉开关还慢，测量窗口里还有 1~2 条大方法编译。

原因是编译日志在编译开始时写一行。24,639 字节的方法编译要十秒出头，这段时间日志一行不涨，看着像稳态，其实 C2 还在忙。把预热下限改成 45 秒后重测三轮，窗口内大方法编译为 0，结果稳定在 103,479~108,181 ns。

编译日志不增长只说明没有新编译开始，不说明在途的编译已经结束。

![同一个配置，只因为开表时机不同，测出的数字差了四倍多](/media/posts/huge-method-node-limit/NodeLimit_-13d4d12a.png)

## 七、编译线程和代码体积

打开节点上限的代价集中在编译期和 CodeCache，不在每次调用的路径上，但这两处都不小。

`LogCompilation` 的 XML 里，每个 nmethod 按耗时最大的那次计：

| 方法 | 只关掉开关 | 节点上限 240,000 |
| --- | --- | --- |
| `mergeFrom(CIS)` | C1 149 ms | **C2 10,482 ms，573,480 B** |
| `mergeFrom(Row)` | C2 1,188 ms | C2 1,679 ms |
| `getSerializedSize` | C2 555 ms | C2 956 ms |
| `equals` | C1 80 ms | C2 1,210 ms |
| `writeTo` | C2 366 ms | C2 586 ms |
| `hashCode` | C1 99 ms | C1 106 ms |
| 六项合计 | 2,437 ms | 15,019 ms |
| `bench.w800` 全部 nmethod | 1,758 个，2.79 MB | 2,477 个，4.69 MB |

![24,639 字节的方法在 C2 上花了 10,482 ms，是 C1 版本的 70 倍](/media/posts/huge-method-node-limit/NodeLimit_-b1365dd8.png)

24,639 字节的方法在只关掉开关时只有 C1 愿意编，149 ms 交差。节点上限放开后 C2 接手，花了 10,482 ms，产出 573,480 字节机器码。编译线程时间涨约 70 倍，代码体积涨到 1.68 倍（整个包）。

达到编译稳态的墙钟时间也从 21~26 秒涨到 45~52 秒。服务刚起的那段时间，编译线程被几个大方法占住，其他方法只能停在低层级。前面那组按「日志停 4 秒就开表」测出反方向结论，就是这么来的。

每次迭代省 73,495 ns，额外编译 12,582 ms。回本点：

```
12,582,000,000 ns ÷ 73,495 ns/iter ≈ 171,000 次迭代
```

按稳态 103,887 ns/iter 折算，约 17.8 秒纯运行时间。三条前提要同时成立：方法在热路径上被反复调用，CodeCache 余量够放下这几个方法的机器码，服务已经过了启动期。

缺一条，成本就从别处冒出来。

## 八、默认值为什么停在 80,000 和 2,000

源码只写了 `Maximum number of nodes`，没有解释为什么是这个数。能确定的是，默认组合下 24,639 字节的方法编不动，每次调用多花时间；只关掉开关，C1 编一版花 149 ms，调用还是慢；把上限放开，每次少花 73,495 ns，代价是 10.5 秒编译线程和半兆机器码。

我的理解是，默认值押注「大方法里热的那一段不值得整段编译」。protobuf 的 `mergeFrom` 是顺序解析，热路径就是整个方法，这个前提不成立。

处置顺序也应该按这个来：先看方法能不能拆。生成器已经把 `buildPartial` 拆成每块 508 字节，它从来没碰到门槛。字段数能控就控，方法能拆就拆。参数用来验证因果，验证完按实测收益决定留不留。

## 九、下次遇到怎么办

看到 `COMPILE SKIPPED`，按三步走。

第一步，先分清谁报的。`too many stack slots used` 归 C1，另外两条 `out of nodes` 归 C2。C1 那条看方法结构和栈上活跃值，不要动节点参数。

第二步，先量字节码。关掉 `-XX:-DontCompileHugeMethods` 之前先确认方法超过 8,000 字节。没超过，节点上限不是原因。关掉开关再看 `out of nodes` 还在不在。

第三步，验因果。`MaxNodeLimit` 必须和 `NodeLimitFudgeFactor` 一起设，fudge 落在上限的 2%~40%。改完看 jitlog 的编译条数，再用 `jcmd <pid> Compiler.codelist` 看目标方法有没有 C2 版本，别只看单次延迟。

开表前等编译真正结束。日志停止增长不等于没有在途编译，大方法的编译可以持续十秒以上。

编译门槛不看你被调用了多少次，只看你的图长到多大、门设在哪儿。
