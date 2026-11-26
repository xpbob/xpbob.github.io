---
title: "模型说这个信号随便用，JFR 一开进程就退了"
slug: jfr-sigusr2-signal-conflict
date: 2026-11-26
category: "eBPF 与系统观测"
tags:
  - "JVM"
  - "JFR"
  - "eBPF"
  - "排障"
summary: "日志只有一行 SIGUSR2 handler called，进程就没了。启动参数里的 OnOutOfMemoryError=kill -12 让第一反应落在 OOM——但 killsnoop 数出 2978 行 12 号信号，发送者全是 JVM 自己，走的是 tgkill(2)、si_code=SI_TKILL。翻 JDK 8 源码，SIGUSR2 是 JFR 采样用的线程挂起协议；应用注册的 handler 顶掉了 JVM 的 SR_handler，两头一起坏。"
---

日志里只有一行 `SIGUSR2 handler called`，紧接着进程就没了。

这是个线上跑着的 Java 程序。刚起来，JFR 采样被打开了一次，前后不过几秒。启动参数里还挂着 `-XX:OnOutOfMemoryError='kill -12 %p'`，第一反应就是 OOM。

挂上 killsnoop 盯这个窗口，刷出 2978 行 12 号信号，发送者全是 JVM 自己。最像的那个解释，当场就站不住了。

## 一、第一反应是 OOM

这个 Java 程序给 SIGUSR2 注册了自己的 handler，收到信号打一行 `SIGUSR2 handler called`，然后走收尾逻辑退出。JFR 采样开关是唯一的变化，代码没动，没发版。

启动参数里那行 `-XX:OnOutOfMemoryError='kill -12 %p'` 让这个现象特别像 OOM：堆爆了，JVM 执行善后脚本，给进程发 12 号信号，撞进应用注册的 handler。

事后整理的信号占用清单里也记着，有 Java 程序把 USR2 用作 OOM 上报。号选在 USR2，怀疑自然先落在内存上。

当年那份排查记录里写过一句「JFR 用到的 heap 内存非常小，按理来说无法触发 oom」。按理来说不算证据。这行日志只说明 12 号信号到过，没说谁发的。

先排 attach 链路。JFR 通过 Attach Listener 起来，`jstack` 走同一条路，拿 `jstack` 试了一遍，没触发，进程活得好好的。

要把 OOM 排掉，只能去数信号本身。OOM 善后真发了信号，形态是固定的。

JVM fork 一个 `/bin/sh` 子进程执行 `kill`，从进程外用 `kill(2)` 打进来，发送者 PID 不等于 JVM pid，接收端 `si_code` 是 `SI_USER(0)`。而且只会有孤立的一次，紧跟在 `java.lang.OutOfMemoryError` 后面。

## 二、killsnoop 把 OOM 排掉了

线上挂上游 master 版 killsnoop 盯 12 号信号。这台机器是 OpenCloudOS 8.10 / OpenJDK 1.8.0_502，这个版本连进程内线程定向的信号也收得到。再触发一次 JFR，进程照样退出，输出刷出满屏：

```text
TIME      PID      COMM  SIG  TPID     RESULT
21:51:44  1881921  java  12   1881943  0
21:51:44  1881921  java  12   1881946  0
21:51:44  1881921  java  12   1881945  0
...
21:51:56  1881921  java  12   1881943  0
```

2978 行 java 事件，`PID` 就是 JVM 自己，`TPID` 落在四个不同的 Java 线程上。

master 版输出不带调用来源列，给它补上按系统调用拆开的能力，再开一个 8 秒的 JFR 窗口分开数。

只挂 `kill(2)` 的视图里 java 发出的 12 号信号 0 行，唯一那 1 行是排查时手动发的一次外部 `/bin/kill -12`。只挂 `tgkill(2)` 的视图抓到 2126 行，`COMM` 全是 `java`。

![排除 OOM：外部 kill(2) 的视图里 java 0 行，OOM 善后该有的形态一条都不沾](/media/posts/jfr-sigusr2-signal-conflict/SIG_-e60618d5.png)

两边对起来，OOM 该有的形态一条都不沾：

| 观察角度 | OOM 善后该有 | 线上抓到 |
|---|---|---|
| 发送者 | `/bin/sh` 子进程，PID ≠ JVM pid | `java`，PID = JVM pid |
| 系统调用 | `kill(2)` | `tgkill(2)` |
| 目标 | 进程 pid | 四个 Java 线程 tid |
| `si_code` | `SI_USER(0)` | `SI_TKILL(-6)` |
| 次数与节奏 | 孤立一次，紧跟 OOM 日志 | 8 秒 2126 行，成对持续 |

接收端和独立基线也对得上。`kill(2)` 是 `SI_USER(0)`，进程内 `pthread_kill` 落到 `tgkill(2)` 是 `SI_TKILL(-6)`。

线上再挂一次 strace：关 JFR 时 12 号信号 0 次，开 JFR 的 8 秒里数到 2337 次 `tgkill(..., SIGUSR2)`、2290 行接收记录，`kill(2)` 一次都没有。

还有更直接的一条：整个窗口没有 `java.lang.OutOfMemoryError`，JFR 用的堆内存又非常小，进程在内存出问题之前就退了。那行 `OnOutOfMemoryError` 自始至终没执行过。

OOM 这条线，到这里被三层数据钉死：信号形态不对、没有发生过 OOM、善后参数没执行过。12 号信号不是外部命令发的，是 JDK 在进程内部发的。往下只剩一件事，翻 JDK 8 源码，看它为什么非要用这个号。

![四步收口：立 OOM 假设、killsnoop 数信号、形态全部对不上、翻源码](/media/posts/jfr-sigusr2-signal-conflict/SIG_-53248d46.png)

## 三、翻源码：SIGUSR2 是 JDK 的线程挂起协议

`hotspot/src/os/linux/vm/os_linux.cpp` 第 165 行：

```cpp
/* Signal number used to suspend/resume a thread */
static int SR_signum = SIGUSR2;
```

SR 是 Suspend/Resume 的缩写。JVM 启动时 `SR_initialize()` 就拿这个号去 `sigaction()`，把 `SR_handler` 装上去（同文件 4454、4463 行）。

从进程起来的第一秒开始，SIGUSR2 就归线程挂起协议用。

JFR 的执行采样一直靠这套机制。Sampler Thread 要采某个 Java 线程，先调 `do_suspend()`，把目标线程状态从 `RUNNING` 改成 `SUSPEND_REQUEST`。

`sr_notify()` 里一句 `pthread_kill(osthread->pthread_id(), SR_signum)`（4473 行），信号就发出去了。

![JFR 执行采样的 suspend/resume 时序，每次采样发两次 SIGUSR2](/media/posts/jfr-sigusr2-signal-conflict/SIG_JFR-d2af0f58.png)

目标线程被打断，进 `SR_handler`。它只保存 ucontext 里的寄存器现场，发一下 `sr_semaphore`，然后 `sigsuspend()` 挂起自己，只等下一次 SIGUSR2。

不回溯栈，不分配内存，满足异步信号安全的要求。

Sampler 拿到现场，`do_task()` 从 ucontext 取栈顶 PC/SP/FP，组装只含栈顶描述的 `JfrSampleRequest`，再把目标线程本地的 safepoint poll 置上 armed。

接着 `do_resume()` 再发一次 SIGUSR2，`sigsuspend()` 返回，目标线程回到 Java 代码。等它跑到下一个 safepoint poll，发现 poll 被 armed，才由它自己在安全状态下完整回溯栈、写下 `ExecutionSample` 事件。

一次采样，两个信号，一个挂起一个恢复。**每采一个 Java 线程发 2 次，按默认周期算，每秒几百个 SIGUSR2。**

`do_suspend()` 等 `sr_semaphore` 用的是 `timedwait(0, 2 * NANOSECS_PER_MILLISEC)`，只有 **2 毫秒**。等不到就 `cancel_suspend()`，这次采样直接记失败（4503、4507 行）。

恢复那侧也是 2 毫秒。这套协议默认对面的 `SR_handler` 一定在位，没有容错余量。

| 机制 | 这次的后果 |
|---|---|
| handler 是进程级属性，同一进程所有线程共享每个信号的处置方式 | 覆盖一次，全进程生效，JFR 采哪个线程都一样 |
| 标准信号不排队，同种信号在处理期间重复到达会被合并 | 每秒几百个信号不会变成几百次通知，只保留一个 pending |
| Java 层每信号仅一个 handler，`sun.misc.Signal.handle()` 会替换 OS 层 JVM 原生 handler | USR2 的 `SR_handler` 被顶掉，不存在「两个 handler 都被调一次」 |

`sun.misc.Signal` 的 Javadoc 写得很清楚：

> Java code cannot register a handler for signals that are already used by the Java VM implementation

真撞上了会抛 `Signal already used by VM or OS`。

可这道检查只覆盖 `Signal.handle()` 这一条路。agent、JNI 库或者在 native 层直接 `sigaction`，都能绕过去。

![一个信号来源，一个 handler 槽位，两头一起坏](/media/posts/jfr-sigusr2-signal-conflict/SIG_-4023ea56.png)

于是两头一起坏。

**应用这头**：JFR 每秒几百个 USR2 全落进自定义 handler，日志刷出 `SIGUSR2 handler called`，handler 里挂的收尾逻辑被触发，进程就退了。信号是采样发的，日志只说明「12 号信号到过」。

**JVM 这头**：`SR_handler` 不在了，没人去发 `sr_semaphore.signal()`，Sampler 每次都在 2 毫秒后超时、`cancel_suspend()`，采样全记失败。就算进程侥幸没退，JFR 也已经采不到东西。

JVM 自己有告警。`os_linux.cpp` 的 `run_periodic_checks()` 里有一条 `DO_SIGNAL_CHECK(SR_signum)`（4979 行）。

`check_signal_handler()` 发现装着的 handler 不是 `SR_handler`，会在 tty 上打 `Warning: SIGUSR2 handler expected:SR_handler found:...`。

它还会 dump 完整的 Signal Handlers 段（5031 行往后）。

这段检查挂在 CheckJNI 的周期性检查下，平时不开就看不到。

## 四、模型给的是 Linux 的表，不是这个 JVM 的表

事故之后回头看，当初挑这个号是这么挑的。想给进程找一路自己用的通知信号，问了模型一句：

> java8程序哪些linux信号可以让用户自定义使用

答案先交代 Java 8 没有 `ProcessHandle`（Java 9 才引入）。`sun.misc.Signal` 依然是唯一的信号捕获方式，然后给了结论：

> 用户可以完全自由定义、且没有任何系统副作用的信号是 SIGUSR1 和 SIGUSR2。

两个里挑了 USR2，进程里注册了 handler。

按 Linux 的信号默认动作表推，这句不算错。USR1、USR2 的默认动作都是终止，语义上留给用户自己定义，操作系统确实不管。

JVM 启动时会把一批信号先装上 handler，那张表至少分三类：

| 类别 | 信号 | 谁在用 |
|---|---|---|
| 关闭与诊断 | HUP / INT / TERM / QUIT | `Terminator` 的 shutdown hook、`kill -3` 的线程栈 dump、attach 工具 |
| 核心运行机制 | SEGV / BUS / ILL / FPE / PIPE / XFSZ | 隐式空检查、StackOverflowError、异常转换、错误报告 |
| JVM 内部协议 | **USR2** / PROF | JFR 的 suspend/resume、JFR CPU 时间采样与 async-profiler |

模型回答的是「Linux 留了哪些信号给用户」。真正要问的是「这个已经跑起来的 JVM 里，还剩哪个信号能用」。后者不在手册里，得看这个进程。

![模型的回复与 JDK 8 源码逐条对照](/media/posts/jfr-sigusr2-signal-conflict/SIG_-430b32c4.png)

事后那份清单把 USR2 标成「双重高危」：JVM 侧 JFR 采样失效，业务侧采样信号误触发收尾逻辑。

同一个号上挤了 JFR 采样和业务通知两方，撞车只是时间问题。

清单按新 JDK 源码整理，路径写 `signals_posix.cpp:178` 和 `:1836-1851`。JDK 8 的同一套东西在 `os_linux.cpp`，行号不同，机制一样。

USR1 也一样。清单末尾注明：Linux / BSD / AIX 上 `SIGUSR1` 是 JVM 预留信号，没有实际收发，主要防止应用拿去用产生语义冲突。

模型给出的「两个都完全自由」，在 JDK 8 上两个都不自由。

表越完整、语气越笃定，越容易让人跳过现场确认。

## 五、下次挑号，先问进程

第一类办法是业务侧换号。事后清单给的顺序：新 JDK 上首选 SIGUSR1（JDK 未发现内置占用），次选 SIGWINCH（非 TTY 的后台进程基本不会误触发）和 SIGSTKFLT（只在 x86 系 Linux 有）。 JDK 8 的 USR1 是预留信号，在 8 上无法选择。

明确别碰的名单比可选项更长：USR2、PROF、HUP / INT / TERM / QUIT、SEGV / BUS / ILL / FPE / PIPE / XFSZ、CHLD。

glibc 还保留 32 / 33 号，`sigaction()` 对它们直接返回 `EINVAL`。SIGKILL、SIGSTOP 压根不可捕获。

第二类是把 JFR 的信号挪开。JDK 8 的 `SR_initialize()` 里读了 `_JAVA_SR_SIGNUM`（4439 行），换个号能立刻验证冲突，要求新号大于 `max(SIGSEGV, SIGBUS)`。

这只是把冲突搬了个位置，JFR 采样、外部 profiler、业务通知还是挤在同一片信号空间里，不推荐当长期方案。

第三类最该先做：**别用标准信号当通知通道**。标准信号不排队、handler 是进程级的、每个信号只有一个 handler，这三条决定了它承载不了「每次发都要执行一次」的语义。

要可靠计数或者多次触发，用 IPC（文件、socket、HTTP）或者实时信号，都比在 JVM 的信号表里找空位稳。

![换信号的三个方向：换号、挪 JFR、改通道，各自代价](/media/posts/jfr-sigusr2-signal-conflict/SIG_-9be31f79.png)

选号之前先问进程：

```bash
# SigCgt 是信号捕获位图，bit N 对应信号 N+1
grep Sig /proc/<pid>/status
```

再验证一遍：开 JFR 和不开 JFR 各跑一遍，或者设上 `_JAVA_SR_SIGNUM` 把 JFR 的信号挪走再开 JFR。进程不退出，就能把冲突锁定在这一个号上。

排查记录里写清工具边界。master 版 killsnoop 输出不带调用来源列，要按 `kill(2)` / `tgkill(2)` 拆开得加 `CALL` 列和 `-c` 参数；这类改法绑在工具版本上，升级一次就可能失效。

更稳的分类只看信号本身，不挂任何 syscall tracepoint：

```bash
bpftrace -e 'tracepoint:signal:signal_generate /args->sig == 12/ {
    printf("code=%d sender=%d target=%d\n", args->code, pid, args->pid); }'
```

前面排除 OOM 用的就是这两列：进程内 JFR 的发送者恒为 JVM pid、`si_code` 是 `SI_TKILL(-6)`；外部命令（包括 OOM 善后脚本）来自另一个进程、`si_code` 是 `SI_USER(0)`。换哪个版本的 killsnoop，这两列都一样读。

模型能答 Linux 留了哪些信号，答不了这个 JVM 已经占了哪些。下次给通知信号挑号，先把 `/proc/<pid>/status` 的 `SigCgt` 读一遍。
