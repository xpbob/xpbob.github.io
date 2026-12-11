---
title: "JDK 28 Ahead-of-Time Code Compilation 实测：提速 0.1% 还是 30.6%，就差在打包方式"
slug: jdk28-aot-code-compilation
date: 2026-12-11
category: "JDK 新特性"
tags:
  - "JDK 28"
  - "JVM"
  - "AOT"
  - "性能"
summary: "同一个 Spring Boot 应用，fat jar 下 JEP 544 的 AOT 机器码只快 0.1%，换成普通 classpath 快 30.6%。三次推翻自己的排查：机器码编了 628 个但全是 JDK 类；日志里 18768 个 Skipping 指向自定义类加载器；解开 jar 后跳过降到 238，启动从 4125 ms 降到 2861 ms。附 cache 与 jar 绑定的坑和生效判据。"
---

同一个 Spring Boot 应用，同一份代码，同一个 JDK 28。

先说测的是什么：JEP 544 的 Ahead-of-Time Code Compilation，下文简称 AOT 机器码。它不是 GraalVM 那种把整个应用编成原生镜像，而是 JDK 的 AOT cache 新加的一层：把训练出来的方法机器码存进缓存，启动时直接加载。

打成 fat jar，打开它，启动快 0.1%，等于没有。

解压成普通 classpath，同样的开关，启动从 4125 毫秒降到 2861 毫秒，快 30.6%。

我花了三天才找到这三百倍的差距在哪。原因不在 JDK，在 Spring Boot 的类加载器。

## 一、先把三条结论放前面

**Spring Boot fat jar 吃不到 AOT 机器码。** 应用类只存类元数据，不编机器码。想用，换成 exploded 或者普通 classpath。

**AOT cache 和 jar 文件绑定。** 重新构建一次，旧 cache 直接作废，报 `size has changed`。CI 流水线里必须每次重训。

**AOT cache 本身值得所有场景上。** 实测 13% 到 55% 的启动收益，一个 flag 生成、一个 flag 消费，环境不匹配会自动回退，不会把应用搞挂。

下面是我怎么从 0.1% 走到 30.6% 的全过程，包括三次推翻自己。

## 二、三代 AOT 是什么关系

![AOT cache 三代演进：先存类，再存 profile，最后存代码](/media/posts/jdk28-aot-code-compilation/AOT_-5e727919.png)

这三代是递进的。

JEP 483（JDK 24）把类加载和链接提前到训练阶段，存进 cache，省的是启动时间。

JEP 515（JDK 25）把方法的执行 profile 也存进去。生产启动时 C2 不用重新收集 profile，直接开编，省的是预热时间。

JEP 544（JDK 28）再加一层：把**按训练 profile 在组装阶段重新编译**的机器码存进 cache。注意不是把训练进程里 JIT 编好的代码直接搬进去，而是组装进程读训练数据重新编一遍。启动时直接加载这段代码，省掉重新编译。

我这次要验证的是第三代。前两代在 JDK 25 那篇已经测过，这次直接跳过。

## 三、第一轮：0.1%，我差点写错结论

负载用的是 Spring PetClinic：Spring Boot 4.0、Tomcat 11、Hibernate 7.4，146 个依赖 jar，启动要加载 15405 个类。我特意加了六个 starter 把它养肥，就是想看看类多了，JIT 会不会成为瓶颈。

第一轮全用 fat jar 跑。三组对照：裸跑、只加载 AOT cache、cache 加机器码。每组五轮取中位。

| 组 | 启动中位 |
|---|---:|
| 无 cache | 8085 ms |
| AOT cache | 7061 ms |
| AOT cache 加机器码 | 7065 ms |

cache 省了 1024 毫秒，12.7%。机器码那组慢了 4 毫秒。

5 轮原始数据：base 是 8268、8085、8504、7801、8050，cache 是 7101、7061、7014、6798、7136，机器码组是 6989、7099、7065、7067、6891。三组极差约 700 毫秒（base 最大，703 毫秒），那 4 毫秒连噪声的零头都算不上。

JEP 544 的框架应用数字是：不带机器码省 50~70%，带上省 65~80%，机器码只多 15 个百分点。另一个 javac 场景里才写「额外 45%」。我这台机器上，这两个数一个都没复现到。

差点就写结论了：JDK 28 的 AOT 机器码是空的。

但有个数不对劲。cache 省的这 1024 毫秒，在另一个加了 38% 依赖的版本上，不多不少还是 1024 毫秒。类多了四成，省下的时间一毫秒没涨。

## 四、第二轮：机器码编了，都是「别人」的

打开 `-XX:+PrintCompilation`，用官方给的 `JDK_AOT_VM_OPTIONS` 只看组装阶段。

`P` 标记表示生成了 AOT 代码，数出来 628 个，全部是 C2 级别（level 4），另有 49 个 `!P` 编译失败不计入。数量和质量都没问题，问题在名字：

`ZipString::hash`、`FileDataBlock::read`、`ZipContent$Loader::sort`，全是 JDK 内部方法和 Spring Boot loader 解压 jar 用的方法。

本该被缓存的业务方法，比如 `DefaultListableBeanFactory::doGetBeanNamesForType`，一个都没有。

顺便交代一个我踩过的坑：一开始我在消费日志里搜 `P`，看到 0 就以为一条都没加载。后来才分清，`P` 表示「生成了 AOT 代码」，`A` 的含义看阶段：组装日志里的 `A` 多半是组装进程自己的 JIT 编译，消费日志里的 `A` 才是「从 cache 加载」。

判据用错了，但方向没错：当时的 cache 消费时，业务方法确实零命中（后来审计确认，重训后的 cache 也能加载 5361 条 JDK 类的机器码，但业务类依然一条没有）。

机器码确实编了，编的全是「别人的」代码。

## 五、第三轮：日志里 18768 个 Skipping

我换了个思路，用 `-Xlog:aot=info` 把组装过程的每一行都打开。

日志刷出来是这样的：

```
Skipping org/springframework/context/annotation/BeanMethod: Not loaded from "file:" code source
Skipping org/hibernate/validator/internal/engine/...: Not loaded from "file:" code source
Skipping io/lettuce/core/RedisPubSubAdapter: Not loaded from "file:" code source
```

成片成片，全是 `Skipping`。我数了一遍，fat jar 训练一次跳过 **18768 个类**。

问题就出在 `Not loaded from "file:" code source` 这半句。

普通 classpath 上，类从磁盘文件读，JVM 记下的 code source 是 `file:/path/to/classes/`。

fat jar 不一样。`BOOT-INF/lib` 下面那 146 个 jar 没有解压，是嵌套在 fat jar 里的。`LaunchedClassLoader` 要加载一个类，得先定位到嵌套 jar，再从里面读出字节码。它记下的 code source 是 `jar:file:/path/to/app.jar!/BOOT-INF/lib/xxx.jar!/`。

JDK 28 的 AOT 只认第一种。

OpenJDK 的 AOT 实现文档（基于源码和实测整理）里写得很清楚：**由自定义类加载器加载的类，缓存里只保存类元数据，不做链接，也不编译代码。** 注意这句话不在 JEP 544 正文里，正文压根没提类加载器的限制。

`LaunchedClassLoader` 就是自定义类加载器。

所以 Spring 的业务类全被挡在门外。Nmethod 里那 4562 条机器码，全是 JDK 类和 loader 自己的方法，业务方法一条没有。

省下的启动时间，跟这些类没关系。

## 六、反转：换个打包方式，30.6%

验证办法：把 fat jar 解开。`BOOT-INF/classes` 打成 classes.jar，146 个 lib jar 原样保留，classpath 变成 147 个 jar 条目。

这一步踩了两个坑。

第一个，`BOOT-INF/classes` 目录里有 `application.properties` 这类资源文件。CDS 看到目录里有非 class 文件，直接报 `Cannot have non-empty directory in paths`。解决办法是把这个目录也打成 jar。

第二个，classpath 必须和训练时逐字节一致。我用一个文件存了 147 条绝对路径，训练和消费都从同一个文件读。文件名大小写不同、顺序变了、少一个条目，cache 都会被拒。

同一个应用、同一份代码、同样的 JVM 参数，重新训练。（下面的 17916 和 4755 是加过依赖之后的 jar 测的，比第五章那组数字大，量级一致。）

| 指标 | fat jar | 普通 classpath |
|---|---:|---:|
| `Skipping` 类数 | **17916** | **238** |
| 方法训练数据 | 5112 | **7782** |
| Nmethod 方法代码 | 4755 | **6901** |
| cache 体积 | 61.7 MB | **207 MB** |

跳过从 17916 降到 238，方法代码多了 45%，cache 大了三倍多。

![同一应用两种打包方式：方法代码 4755 对 6901，机器码收益 0.1% 对 30.6%](/media/posts/jdk28-aot-code-compilation/AOT_-334cc7a0.png)

跑三组，每组七轮，随机端口：

| 组 | 中位 | 极差 |
|---|---:|---:|
| 无 cache | 8864 ms | 719 |
| AOT cache（无机器码） | 4125 ms | 430 |
| AOT cache（有机器码） | **2861 ms** | 142 |

**cache 省 53.5%，机器码再省 30.6%，合计从 8864 降到 2861，省 67.7%。**

同一应用，fat jar 下机器码 0.1%，普通 classpath 下 30.6%。

不是功能没兑现，是 fat jar 把它关在门外了。

## 七、再看消费侧，证据更硬

编进去了是一回事，消费时真的被加载是另一回事。`-Xlog:aot=info` 看启动日志：

```
Using AOT-linked classes: true
Loaded 7809 AOT code entries from AOT Code Cache
```

普通 classpath 加载了 7809 条 AOT 代码。

同样用当前 jar 重新训练的 fat jar cache：

```
Loaded 5361 AOT code entries from AOT Code Cache
```

5361 条，不少。但全是 JDK 类的机器码，应用类一条没有，训练时就被跳过了。

这就是为什么 fat jar 的机器码收益只有 0.1%。省下的全是不值钱的 JDK 类机器码，启动热点一个没覆盖。

## 八、顺带踩到的坑：cache 和 jar 绑定

回头审计历史数据，之前的 cache 全废了。日志：

```
This file is not the one used while building the AOT cache:
  'app.jar', size has changed
shared class paths mismatch
Unable to map shared spaces
```

因为我中途改过 pom 重新构建，jar 从 64 MB 变成 122 MB。

**AOT cache 校验 classpath 上每个文件的大小和时间戳。** 重新构建一次，旧 cache 直接作废。

那份实现文档里还写了，把 jar 复制到另一个目录也会被拒绝，因为复制会改时间戳。想复用只能用符号链接，指向训练时的原文件。

CI 流水线里这条很致命。每次构建产出的 jar 都不一样，cache 必须跟着重训。训练一次要几十秒，得算进构建时间。

体积也要算。fat jar 的 cache 是 61.7 MB，exploded 的是 207 MB。因为应用类全编进去了，机器码本身就占空间。放进容器镜像，等于多带一份应用。

上不上，先算这笔账。

还有个细节：`AOTCodeCaching` 这个 flag，b26 上默认显示 `false`，但实际行为等同开启。我做了三组训练验证：默认 6901 条，显式 `+AOTCodeCaching` 是 6898 条，显式 `-AOTCodeCaching` 才是 0 条。想做干净对照，必须显式关。

训练方式也有坑。一步式的 `-XX:AOTCacheOutput` 会在训练进程退出后 fork 一个组装进程。我一开始用 `kill -9` 结束训练进程，结果组装进程也被打断，cache 文件根本没生成。

后来改成两步式，稳定了：

```
# 第一步，跑应用记录训练数据
java -XX:AOTMode=record -XX:AOTConfiguration=app.config -cp ... Main

# 第二步，只组装，不跑应用
java -XX:AOTMode=create -XX:AOTConfiguration=app.config -XX:AOTCache=app.aot -cp ... Main
```

第二步不跑应用，只按训练 profile 编译方法。`Nmethod`、`MethodTrainingData`、`Skipping` 这些组装统计单独看，干净。

## 九、怎么确认缓存真的生效了

AOT cache 有个讨厌的特性：**不生效的时候，默认只打一行警告，然后静默回退。** 应用照常启动，只是慢。你不主动查，根本不知道 cache 有没有用上。开日志：

```bash
java -Xlog:aot=info -XX:AOTCache=app.aot -cp ... Main
```

看两行：

```
Using AOT-linked classes: true (static archive: has aot-linked classes)
Loaded 7809 AOT code entries from AOT Code Cache
```

第一行说明类链接生效了，第二行说明加载了多少条机器码。

如果看到的是：

```
This file is not the one used while building the AOT cache: 'app.jar', size has changed
shared class paths mismatch
Unable to map shared spaces
```

那就是 cache 被拒了，整份作废。

我把之前的测试全用这个方法过了一遍：

| 场景 | 加载 AOT 代码 | 结论 |
|---|---:|---|
| fat jar（旧 cache） | 0 | 缓存被拒，jar 变了 |
| fat jar（当前 jar 重训） | 5361 | 只有 JDK 类 |
| exploded | 7809 | 含应用类，完整生效 |
| javac | 3604 | 完整生效 |
| 自建批处理 | 1031 | 完整生效 |

只有开了日志，你才知道那 5361 条全是 JDK 类的，应用类一条都没有。

还有一个更细的开关，`-Xlog:aot=codecache`，能看到每条机器码的加载结果。排查「为什么某个方法没生效」的时候有用。

## 十、其他场景：什么负载吃得下

同一个 JDK，我另外测了三个场景，全部用日志确认了缓存生效：

| 场景 | AOT 代码加载 | cache 收益 | 机器码额外收益 |
|---|---:|---:|---:|
| Spring Boot fat jar | 5361（仅 JDK 类） | 12.7% | **0.1%** |
| Spring Boot 普通 classpath | 7809 | **53.5%** | **30.6%** |
| javac 重复编译 | 3604 | 55.1% | 3.0% |
| 自建批处理 | 1031 | 38.2% | 无 |

![五个场景实测：cache 最高省 55%，机器码只有一处 3%](/media/posts/jdk28-aot-code-compilation/AOT_-72ff23ee.png)

四行数据指向同一件事：**类由 app class loader 加载，机器码才有机会生效。** 剩下的差别只在负载有没有稳定热点。

javac 只有 3%，因为它的耗时分散在大量小方法上。Spring Boot 启动能拿到 30.6%，因为启动路径集中，热点明确。

判断你的负载吃不吃得到，看三条：

**类是不是由 app class loader 加载的。** fat jar、自定义加载器、OSGi、热部署框架，这几类都要先解决加载方式。

**启动路径上有没有稳定的热点。** 每次启动走的代码路径越一致，训练出来的机器码命中率越高。

**单次运行时间够不够长。** 太短不划算，因为映射 cache 本身有固定开销。那份实现文档里测过 `-version`：用缓存反而从 0.71 秒变成 0.82 秒，直接变慢。进程太短，这笔开销收不回来。

再算一笔 CPU 账，更反直觉：同一个应用，不加 cache 时进程 user 时间 14.76 秒，加机器码后 11.50 秒，**省了 22% 的 CPU**。但墙钟只从 5.20 秒降到 4.59 秒，快 12%。

JIT 编译跑在后台的 `C1 CompilerThread` 和 `C2 CompilerThread` 上，4 核机器上跟应用线程并行，不抢资源。省了，但没省到瓶颈上。

我把它限制到 2 核再测，让 JIT 真去抢 CPU。前四轮机器码组确实领先，第四轮高 6%。但第七轮就被 base 组追平了，稳态三组差别在 5% 以内。

原因在 AOT 代码的质量。我在消费端数过，3831 次 AOT 代码加载里，有 2038 次立刻被标记 `made not entrant`，被 JIT 重新编译的版本替换掉。

JEP 544 自己解释了为什么。AOT 编译时类还没初始化，`static final` 字段的值不知道，不能当编译期常量内联。所以 AOT 代码天生比 JIT 代码保守。

省的是「编译这个动作」的 CPU，代价是「编出来的代码」差一点。两者相抵，稳态就平了。

## 十一、你的项目该怎么用

三条，按优先级。

**第一步，先上 AOT cache，不要碰机器码。** 一个 flag 生成、一个 flag 消费，所有场景都有收益，环境不匹配自动回退。这是白捡的。

**第二步，确认你的打包方式。** 如果是 fat jar，机器码这条先放下。

想用，最省事的做法是构建完之后解开 jar：

```bash
mkdir -p app && cd app
unzip ../app.jar
jar cf classes.jar -C BOOT-INF/classes .
CP="classes.jar:$(ls BOOT-INF/lib/*.jar | tr '\n' ':')"
```

训练和消费都用这个 147 条目的 classpath，主类换成 `org.springframework.samples.petclinic.PetClinicApplication`，不再走 `JarLauncher`。

容器镜像里这么做也合适：基础镜像层放 lib，应用层只放 classes.jar，改代码不用重传依赖。

这一步能拿到 30% 的启动提升。

**第三步，如果想再榨一点，让训练覆盖真实热点。** 训练阶段要跑真实的请求，不能只启动就退出。我测过只启动就退出的训练，编出来的全是 loader 自己的解压方法，消费时一条都用不上。

回头看这三次推翻，每一次我都以为到答案了。

第一次：机器码没兑现，JEP 544 是空的。
第二次：编了 628 个，但零命中，以为是热点不够。
第三次：日志里 18768 个 Skipping，才看到类加载器。

前两次都不算错，只是看的地方不对。机器码确实编了，热点确实也不够，但最要命的那一层，是应用类压根没进 cache。

技术排查最容易错的地方，不是数据算错，是归因错。同一个现象有三种解释，选哪种，取决于你往下挖了几层。

JEP 544 的能力是真的，但它对部署形态有要求。OpenJDK 的 AOT 实现文档第 7.4 节写了自定义类加载器的限制，只是很多人（包括我）第一遍读的时候跳过了。这条限制不在 JEP 544 正文里，得翻实现文档或源码才看得到。
