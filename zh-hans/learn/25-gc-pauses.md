# 25. 垃圾回收器停顿

Nabi 用垃圾回收器释放内存，大多数程序从不需要考虑它。但有时间预算的程序，例如每秒绘制 60 帧的游戏、音频回调、要在几毫秒内响应的服务器，需要知道回收器何时让程序停下，以及如何让这些停顿远离不能等待的部分。本章介绍停顿是怎样产生的，如何观察它们，以及 `bare::gc` 中用来缩短停顿或避开停顿的控制手段。

## 停顿从何而来

回收器会让所有线程短暂停顿。回收分为两种：

- **minor** 回收只查看上次回收以来分配的对象。它的开销大约等于其中存活下来的部分，而不是堆的大小，所以在大多数新对象很快死亡的常见情况下，它很短。每分配完一次年轻代预算（32 到 512 MiB，取决于堆的大小）就运行一次。
- **full** 回收查看所有对象。在 32 MiB 及以上的堆上，它在程序运行的同时进行标记，只让程序短暂停下两次：一次在开始，一次在结束。之后的清扫也与程序并行运行，分配速度快于标记器标记速度的线程会帮助标记（mark assist），而不是让所有线程停下。

全局停顿（stop-the-world）期间的工作分摊到各个 CPU 上：回收器最多用七个辅助线程进行标记。

## 观察停顿

`NABIR_GC_LOG=1` 在 stderr 上为每次回收打印一行，`NABIR_GC_STATS=1` 在程序退出时打印摘要，包括每种回收的 p50、p90、p99 和最长停顿（[工具](16-tools.html#垃圾回收器停顿)）。程序可以用 `bare::gc::stats()` 读取同样的计数器：

```nabi
use bare::gc;

let before = gc::stats();
for i in 0..100000 { let _s = f"temporary {i}"; }
gc::collect_young();
let s = gc::stats();
println(f"minor collections ran: {s.minor > before.minor}");
println(f"within budget: {gc::collect_young_within(4.0)}");
```

```output
minor collections ran: true
within budget: true
```

`stats()` 会短暂地获取回收器的锁：每帧或每次导出指标时读一次即可，不要在热循环中调用。

`gc::counters()` 更便宜：只有几次原子读取，不加锁也不分配，每帧都可以调用。它给出停顿次数、停顿的总时长和最长一次、已分配的字节数，以及年轻代有多满。`gc::last_pauses()` 按从旧到新的顺序列出最近 64 次停顿（`gc::PAUSES_KEPT`），每一项都带有种类、开始时间、时长和到达安全点的时间：

```nabi
use bare::gc;

let before = gc::counters();
for i in 0..100000 { let _s = f"temporary {i}"; }
gc::collect_young();
let now = gc::counters();
println(f"paused: {now.pauses > before.pauses}, allocated: {now.allocated > before.allocated}");
let pauses = gc::last_pauses();
let last = pauses[pauses.len() - 1];
println(f"last pause: {last.kind:?}, the newest: {last.number == now.pauses - 1}");
```

```output
paused: true, allocated: true
last pause: Minor, the newest: true
```

这些计数器是逐个读取的，所以中间发生的停顿可能让它们稍有出入。`gc::thread_allocated()` 精确给出本线程分配的字节数。`gc::allocated()` 统计所有线程，其他线程的分配会以块为单位提前计入。

## 在帧之间回收

`gc::collect_young()` 立即运行一次 minor 回收。两帧之间或两个请求之间是开销最低的时机：此时这一帧的垃圾已经死亡，存活下来的很少。`gc::collect_young_within(ms)` 只在最近几次 minor 回收表明它能在 `ms` 毫秒（这一帧剩余的时间）内完成时才运行，并返回是否运行了。full 回收正在标记时，两者都不做任何事：标记会自行完成，不会造成长停顿。

`gc::collect()` 则完全不同：它是一次全程让所有线程停下的 full 回收，还会移动对象以压缩堆。在一帧中调用它是最慢的选择。

## 停顿目标

`gc::set_pause_goal(ms)` 要求回收器让每次停顿保持在 `ms` 毫秒左右。它根据最近几次 minor 回收的开销确定年轻代的大小，使 minor 回收符合目标；每次 full 回收都并发标记；并且从不自行压缩堆：

```nabi
use bare::gc;

gc::set_pause_goal(2.0);
let kept: List<str> = [];
for i in 0..200000 {
    let s = f"item {i}";
    if i % 100 == 0 { kept.push(s); }
}
println(f"{kept.len()} kept, young budget at most 128 MiB: {gc::stats().young_budget <= 128 << 20}");
gc::set_pause_goal(0.0);
```

```output
2000 kept, young budget at most 128 MiB: true
```

这是目标，不是保证：存活堆快速增长时，停顿可能更长。`set_pause_goal(0.0)` 恢复默认的大小设定。

## 让回收配合帧循环

`gc::Frame` 把前两节合在一起，用于帧循环。`Frame::new(ms)` 把停顿目标降到 `ms`，但从不提高它：有多个帧时，最小的预算就是目标。在一帧的工作开始时调用 `begin`，结束时调用 `end`，并传入距离下一帧还剩的毫秒数：

```nabi
use bare::gc;

let frame = gc::Frame::new(2.0);
let before = gc::counters().pauses;
let idle = 0;
let seen: u64 = 0;
for _ in 0..120 {
    frame.begin();
    let lines: List<str> = [];
    for i in 0..20000 { lines.push(f"line {i}"); }
    let done = frame.end(10.0);
    if done.collected { idle += 1; }
    seen += done.pauses;
}
println(f"collected between frames: {idle > 0}");
println(f"every pause reported: {seen == gc::counters().pauses - before}");
gc::set_pause_goal(0.0);
```

```output
collected between frames: true
every pause reported: true
```

在 `begin` 和 `end` 之间，由分配触发的 minor 回收会一直等到再分配半个年轻代，所以它很少落在帧的工作中。`end` 改在空闲时间里运行它：条件是下一帧本来就会触发它，并且最近几次 minor 回收表明它能在剩余时间内完成。内存始终有界：超过这一半后，回收就在当下运行；年轻代满了之后，即使放不进剩余时间，`end` 也会回收。

`end` 返回一个 `FrameGc`，说明这一帧里回收器做了什么：

- `pauses`、`pause_ns` 和 `max_pause_ns`：从 `begin` 到 `end` 结束之间的停顿次数、总时长和最长一次（无论有多少次）。
- `allocated`：本线程在这一帧中分配的字节数。
- `young_used`：年轻代有多满，从 0 到 1。
- `collected`：`end` 在空闲时间里运行了一次 minor 回收；`forced`：因为年轻代已满，即使放不进剩余时间也运行了。
- `over_budget`：有一次停顿超过了传给 `new` 的预算。

把 `over_budget` 为真的帧记下来，就能找到造成问题的停顿。多个线程上打开的帧都会推迟回收。打开的帧会一直推迟回收，直到 `end` 关闭它，或在放弃这一帧的工作时由 `cancel` 关闭它（不回收就关闭帧），或开始它的线程结束。

## 不能停顿的帧

在 `gc::no_collect(f)` 内，直到 `f` 返回之前，任何线程上的分配都不会启动回收。如果年轻代预算在其中用完，堆会改为增长，回收推迟到该区域之后：

```nabi
use bare::gc;

let before = gc::stats().collections;
let (n, during) = gc::no_collect(|| {
    let lines: List<str> = [];
    for i in 0..10000 { lines.push(f"line {i}"); }
    (lines.len(), gc::stats().collections - before)
});
println(f"{n} lines drawn, {during} collections meanwhile");
```

```output
10000 lines drawn, 0 collections meanwhile
```

让区域保持简短，例如一次绘制调用或一个音频缓冲区：堆会按区域内分配的全部内容增长（由 `GcStats::grown_bytes` 统计）。在区域内，堆上限依然有效。任何线程上有区域打开时，`collect_young_within` 和 `Frame::end` 都不会回收。

## 一帧内的值

`Arena<T>` 把一帧的值存放在一个缓冲区中。`alloc` 就地追加一个值，因此回收器既不需要为每个值分配对象，也不需要追踪它们；`reset` 一次清空 arena，并保留缓冲区供下一帧使用：

```nabi
use bare::gc::{Arena, ArenaRef};

struct Spark { x: f64; y: f64; }

let sparks: Arena<Spark> = Arena::with_capacity(1024);
let first: ArenaRef<Spark> = sparks.alloc(Spark { x: 1.0, y: 2.0 });
for i in 0..99 { _ = sparks.alloc(Spark { x: i as f64, y: 0.0 }); }
println(f"{sparks.len()} sparks, first at x {sparks.get(first).x}");
sparks.reset();
println(f"after reset: {sparks.len()} sparks, first still there: {sparks.holds(first)}");
println(f"try_get: {sparks.try_get(first) == none}");
```

```output
100 sparks, first at x 1
after reset: 0 sparks, first still there: false
try_get: true
```

`ArenaRef` 是普通数据，可以存放在任何地方。每次 `reset` 都开始一个新的代，在此之前取得的引用在 `get` 中会触发 panic（`try_get` 返回 `none`）：过期的引用永远读不到下一帧的值。活得比一帧更久的值应放在 `List` 或 `GcPtr` 中。

## 内存上限

`gc::set_heap_limit(bytes)` 让堆保持在某个大小附近：接近上限时回收更早进行，达到上限后进行 full 回收。仅存活数据就超过上限时，程序也不会失败；堆会一点一点地超出上限增长。

```nabi
use bare::gc;

gc::set_heap_limit(64 << 20);
for round in 0..50 {
    let block: List<i64> = List::filled(262144, round);
    if block[0] != round { println("lost"); }
}
let s = gc::stats();
println(f"heap within the limit: {s.live_bytes <= 96 << 20}");
gc::set_heap_limit(0);
```

```output
heap within the limit: true
```

## 游戏循环

[游戏循环示例](../examples/game-loop.html)把这些组合在一起：停顿目标、放在帧 arena 中的粒子、在 `no_collect` 内绘制，以及在每帧剩余时间内进行的 minor 回收。

这一切背后的规则见标准库规范（[bare 1.6.10 至 1.6.18](../spec/refs-standard-libraries/100-bare/106-gc-pin.html)）和语言参考（[7.5](../spec/refs-lang/007-runtime/705-concurrent-collection.html)）。

## 延伸阅读

- 下一章：[26. 热重载](26-hot-reload.html)
