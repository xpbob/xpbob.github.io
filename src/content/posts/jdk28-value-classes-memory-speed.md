---
title: "JDK 28 值类：省一半内存，慢三成"
slug: jdk28-value-classes-memory-speed
date: 2026-12-01
category: "JDK 新特性"
tags:
  - "JDK 28"
  - "JVM"
  - "内存"
  - "性能"
summary: "JDK 28 EA b26 实测：1M 元素单 int 值类数组每元素 8 字节，identity record 20 字节，省 60%；但遍历 0.474 对 0.367 纳秒，慢 29%，双 int 值类慢 49% 还倒亏 40% 内存。能不能扁平不看是不是 value，看字段总宽加 null 标志能不能塞进 64 位。顺带核实：primitive patterns 的撤销还停在公告层，b26 里照样能编译运行。"
---

8 字节对 20 字节，省 60%。0.474 对 0.367 纳秒，慢 29%。

同一台机器、同一个构建、同一段循环。值类数组在内存上赢了，在速度上输了。

JDK 28 后天（12 月 3 日）拉分支。趁特性清单还没定，我把值类实测了一遍。

## 一、省内存，不省时间

JDK 28 的特性列表里有个奇怪的组合：值对象（JEP 401）进来了，连续预览五次的 primitive patterns 被撤了。

我关心的是值类到底能兑现什么。拿 11 月 30 日的 EA 构建 b26 在 test 机上跑了一组对照：1M 元素的单 int 值类数组，每个元素 8 字节；同样内容的 identity record 数组 20 字节。内存省了 60%。

然后遍历同一个数组求和。值类 0.474 纳秒/元素，identity 0.367。慢了 29%。

宣传里那个 1.47 倍提速没有出现。倒不是官方骗人，是条件不同。

## 二、内存：能扁平的只是窄值类

值类真正的卖点是扁平化。JVM 可以把值对象内联到数组槽里，不再存指针。

我分配 1,000,000 个元素的数组，用 `System.gc()` 前后的堆差值算每个元素的占用，每种配置跑三次，结果一致：

| 值类字段 | 空数组 B/元素 | 填满 B/元素 |
|---|---:|---:|
| 单 int，identity | 约 4 | 约 20 |
| 单 int，value | 约 8 | 约 8 |
| 双 int，identity | 约 4 | 约 20 |
| 双 int，value | 约 4 | 约 28 |
| 单 long，value | 约 4 | 约 28 |

![值类省内存，但只省窄的那种：1M 元素数组每元素占用，单 int 值类 8 B 省 60%，双 int 值类 28 B 反而贵 40%](/media/posts/jdk28-value-classes-memory-speed/JDK28_-a078763c.png)

单 int 值类填满之后还是 8 字节，没有增长。说明元素真的被摊平在数组里，没有独立对象。identity 版填满后从 4 涨到 20，多出来的是 1M 个 16 字节的对象。这台机的 JDK 28 默认开着紧凑对象头（Compact Object Headers），对象头只有 8 字节：8 加 4 字节 int，补齐到 16。

表里双 int 的 identity 同样是 20 B/元素，不是笔误。8 字节头加两个 int 正好 16，两种 identity 对象一样大。

双 int 和单 long 的值类就没这个待遇。空数组 4 字节（还是引用），填满 28 字节，比 identity 版贵 40%。

原因在槽宽。JEP 401 的例子里，`Integer[]` 每个元素就是一个 64 位字：1 位 null 标志加 32 位 int。值本身加标志位塞不进 64 位，就没法这么存。

![能不能扁平，看值加 null 标志能不能塞进 64 位：单 int 33 bit 塞得进，双 int 65 bit 超了 1 bit 退化为指针](/media/posts/jdk28-value-classes-memory-speed/JDK28_-b5626f50.png)

单 int 是 32 位，加 1 位标志，33 位，塞得进 8 字节槽。

双 int 是 64 位，单 long 也是 64 位，加标志位就是 65 位，超了。JVM 退回指针加堆对象。实测每个对象 24 字节，比 identity 的 16 字节还大，所以填满是 28 B/元素而不是 20。

所以「值类省内存」这句话要加限定：**字段总宽加 null 标志不超过 64 位的值类才省。** Inside Java 那篇原文写了同样的限制：64 位及以上字段的值类，在可空字段和数组里通常扁平不了。宣传里的 1.47 倍，用的是把五个字符打进 30 位的紧凑值类，不是随便两个 int。

## 三、速度：和宣传反着来

内存省了，速度呢。

同一台机器、同一个构建、同一个循环，1M 元素遍历求和取中位。单 int 每次 50 轮跑五批，双 int 每次 30 轮跑三批，每批里 identity 和 value 交替跑：

| 数组 | 各批 ns/元素 | 中位 |
|---|---|---:|
| 单 int，identity | 0.367 / 0.367 / 0.376 / 0.367 / 0.372 | 0.367 |
| 单 int，value | 0.474 / 0.474 / 0.467 / 0.474 / 0.474 | 0.474 |
| 双 int，identity | 0.554 / 0.540 / 0.538 | 0.540 |
| 双 int，value | 0.799 / 0.803 / 0.816 | 0.803 |

![省内存的代价是遍历慢了：单 int 值类 +29%，双 int 值类 +49%](/media/posts/jdk28-value-classes-memory-speed/JDK28_-0ff70822.png)

单 int 值类慢 29%，双 int 值类慢 49%。

倍数会抖，方向不会。换时段重测，单 int 的 identity 侧在 0.36~0.41 之间动，慢的幅度跟着在 16%~31% 之间走；双 int 落在 1.40~1.52 倍。读幅度时留出这个余量。

双 int 慢得更多。28 字节/元素就是它没扁平化的直接证据：还是引用加堆对象。内存没省下来，值类的访问路径又比普通 record 多一层处理，收益没拿到，开销先来了。

单 int 确实扁了，但没跑赢 identity 版。填 1M 个元素，identity 版 12~13 ms，值类版 15~16 ms。48 MB 小堆下，identity 版触发 1 次 young GC，值类版 0 次。内存压力确实小，访问速度反而更慢。

官方博客那个 1.47 倍，是在 Apple M4 Pro 上测的，负载是把 5 个字符打包进 30 位的 `CharSequence` 实现，比较路径完全不同。我这台是 4 vCPU 的共享云主机，identity 对象又是连续分配出来的，遍历时局部性本来就不差。

这个微基准里 identity 版没有吃到惩罚。1M 个对象按顺序分配，地址连续，16 字节一个，遍历基本是顺序访问。值类要赢，得是那种对象散落在堆里、每读一个元素都要跳一次指针的负载。

还有一个不能忽略的因素：这是预览特性。JEP 401 写了，无法扁平化和标量化时 JVM 退回普通堆引用，C2 对值类数组的优化在 b26 上大概率还没磨完。

能确定的是：**别按宣传数字做容量规划。** 内存收益是结构性的，8 字节就是 8 字节；速度收益要看你的负载能不能让 JIT 把值类彻底吃掉。

## 四、值类改的不只是内存布局

JEP 401 给类加了一个 `value` 修饰符。语法很轻：

```java
value record Point(int x, int y) {}
```

代价是身份没了。下面这些都是我在 JDK 28 b26 上跑出来的：

```java
Point p1 = new Point(1, 2);
Point p2 = new Point(1, 2);
PointI i1 = new PointI(1, 2);   // 同样的字段，identity record
PointI i2 = new PointI(1, 2);
```

| 观察项 | 值类 | identity record |
|---|---|---|
| `p1 == p2` | true | false |
| `Objects.hasIdentity` | false | true |
| `synchronized (p1)` | `IdentityException` | 正常 |
| `new WeakHashMap().put(p1, 1)` | `IdentityException` | 正常 |

`String` 的 `hasIdentity` 是 true，值类永远返回 false。

最容易踩的是平台类。JEP 401 把 30 个类声明成了值类，包括 `Integer`、`Long`、`LocalDate`、`Optional`。它们是否变成值类，取决于运行时开不开预览：

```
不带 --enable-preview：hasIdentity(LocalDate) = true，同值 == false
带   --enable-preview：hasIdentity(LocalDate) = false，同值 == true
```

同一份 class 文件，开关一拨，`LocalDate` 的 `==` 语义就变了。以前靠 `==` 判断「是不是同一个对象」的代码，在预览下会得到完全不同的结果。

class 文件里也能看到区别。`javap -v` 打出来，值类的 flags 是 `ACC_FINAL`（0x0010），identity record 是 `ACC_FINAL, ACC_IDENTITY`（0x0030）。`ACC_IDENTITY` 就是取代 `ACC_SUPER` 的那一位。

还有序列化。value record 直接写出了 46 字节，没问题。非 record 的值类我试了一个带 `int` 字段的，`ObjectOutputStream` 直接抛 `InvalidClassException`，必须自己实现 `writeReplace` 和 `readResolve`。

## 五、顺带说件事：primitive patterns 被撤了

JDK 28 还有个变化，跟值类有关但不是一回事。

Primitive Types in Patterns、instanceof、switch 曾经连续五次出现在预览名单里：JDK 23 的 JEP 455、24 的 488、25 的 507、26 的 530、27 的 532。第六次预览的草稿 JEP 已经写好，11 月 9 日被 Amber 组撤了。

撤销公告写得很直接：这个特性会从 JDK 28 移除，连 `--enable-preview` 都不再提供。

一个预览了五次的特性，按惯例该转正了。结果是被撤掉，接棒的只补回来一小块。

被撤掉的东西原来能干什么？JDK 27 上这段代码能编译能跑：

```java
static String kind(Object o) {
    return switch (o) {
        case int i -> "int:" + i;
        case double d -> "double:" + d;
        case long l -> "long:" + l;
        default -> "other";
    };
}
```

它解决的是 Java 模式匹配里一个长期别扭的地方：`instanceof` 只能判断引用类型。你想知道一个 `Object` 里装的是不是 int，得先判断 `Integer`，再拆箱。

更值钱的是它带进来的精确转换语义（exact conversion）。我把装箱和基本类型两条路径都跑了一遍，JDK 27 上是这样（JDK 28 b26 输出逐行相同）：

```
int:42
double:42.0
double:42.5
long:7
Integer(7) instanceof byte = false
Long(7) instanceof int    = false
int 7 instanceof byte     = true
int 300 instanceof byte   = false
42.5 instanceof int       = false
-0.0 instanceof int       = false
```

规则分两层，别混着记。

表达式是 `Object` 这类引用时，先做引用转换，看装箱类型。`Integer(7)` 匹配 `int`，匹配不了 `byte` 和 `long`；`Long(7)` 也匹配不了 `int`。值再合适都没用。`Double(7.0)` 同样匹配不了 `int`，可 7.0 转 int 明明无损。

表达式是基本类型时，才按值做精确转换。`7` 进得了 `byte`，`300` 进不了；`7.0` 进得了 `int`，`42.5` 丢小数、`-0.0` 丢符号，都进不了。

静态类型是 `Integer` 的表达式连 `instanceof byte` 都编译不过，`Integer` 只能拆成 `int`。

基本类型之间不用自己写范围检查，这套机制把「能不能无损转过去」变成了语言层面的判断。

撤它的原因写得很清楚。Amber 组的原话大意是：Valhalla 正在探索 Java 数值类型的新方案，包括用户自定义数值类型。新的数值类型需要支持精确转换，反过来也一样。Valhalla 还在演进，这时候把 primitive patterns 按现在的精确转换定义定稿，太早了。

值类允许你写 `value record Celsius(int v)`，将来还可能允许它参与数值运算和模式匹配。那么「Celsius 转 int 算不算精确转换」「`42 instanceof Celsius` 该不该成立」「int 和 Celsius 谁先匹配」这些问题，现在没有答案。

先把规则定死，后面就得兼容。所以宁可撤回。

补位的特性叫 Constant Patterns。官方说它有两块：常量出现在模式里，比如 `case Point(0, 0)`，省掉一些 `when`；外加 switch 对基本类型的扩展支持。但它给不了带精确转换的类型模式，不能把 primitive 绑定到变量上做值判断。原来那套能力，没有等价物。

## 六、公告撤了，构建里还在

这是我最想写清楚的一点。

公告说 primitive patterns 从 JDK 28 移除。我拿 11 月 30 日最新的 b26 试了：

```
javac --release 28 --enable-preview PrimPat.java   → 通过
java  --enable-preview PrimPat                     → int:42 double:42.0 ...
```

编译运行都正常，输出和 JDK 27 一模一样。也就是说，截至这个构建，撤销还停在公告层，代码还没落地。

![primitive patterns 时间线：五次预览后撤销公告，但 b26 构建里还能编译运行，撤销与代码落地之间隔着构建号](/media/posts/jdk28-value-classes-memory-speed/JDK28_-57f40138.png)

12 月 3 日拉分支之后，JDK 28 只收修复，留给它落地的时间不多了。要么赶在 RDP1 前进，要么这个「移除」会拖到后续构建。

写代码的人不用等这个细节：预览特性本来就不该出现在生产代码里。但如果你在教材料、内部培训、技术分享里用了 `case int`，现在就该改了。

## 七、迁移清单

正在用 primitive patterns 的：

1. `case int i` / `case double d` 改成 default 分支加显式范围判断，或者用 `case Integer i when ...`。
2. `o instanceof int` 换成 `o instanceof Integer` 就行，装箱场景本来只看类型。要自己写边界的是基本类型场景：`i instanceof byte` 换成 `i >= Byte.MIN_VALUE && i <= Byte.MAX_VALUE`，通过了再手动转换。
3. 别等 Constant Patterns：草案还没发布，它补的是常量模式和 switch 扩展，精确转换那套没有接班人。

准备用值类的：

1. 先量，别信宣传。用堆差值或 `Instrumentation` 测你的数组每元素到底几字节，确认它有没有扁平。
2. 搜 `synchronized` 和 `WeakHashMap`，这两处在值类上直接抛 `IdentityException`。`System.identityHashCode` 不抛异常，但语义悄悄变成按字段值算哈希。拿它当身份标识的代码会静默出错。
3. 检查 `==`。值类的 `==` 是不可区分比较，字段里有 `float`/`double` 时，多个 NaN 的位模式不同，`==` 为 false，而 record 默认的 `equals` 为 true。
4. 非 record 的值类要实现 `writeReplace` 和 `readResolve`，否则反序列化直接失败。
5. 平台类（`Integer`、`LocalDate` 这批）在预览下的 `==` 语义会变，别在预览环境里依赖对象身份。

RDP1 之后，JDK 28 的语言特性就定了。值类大概率还要在 28、29 继续预览；primitive patterns 要等 Valhalla 把数值类型的语义定下来，才可能换个样子回来。这两件事的先后顺序，是这套语言现在最微妙的地方：新特性为了给更新的特性让路，可以退回去重做。

能不能扁平，不看你是不是 value，看字段加 null 标志能不能塞进 64 位。
