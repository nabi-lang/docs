# 29. WebAssembly

Nabi 可以为三个目标构建 WebAssembly。其中两个在浏览器之外、在 wasmtime 这样的 WASI 运行时中运行；WASI 是这类运行时提供给模块的系统接口，涵盖文件、时钟、套接字等。第三个通过工具链自带的一个小型 JavaScript 宿主，在浏览器或 Node.js 中运行。

| 目标                     | 构建结果                       | 运行环境                                      |
| ------------------------ | ------------------------------ | --------------------------------------------- |
| `wasm32-wasip2`          | 带套接字的 WASI preview 2 组件 | wasmtime 及其他组件运行时                     |
| `wasm32-wasip1-threads`  | 带线程的 WASI preview 1 模块   | wasmtime 46 及更早版本、WAMR 的 iwasm、wasmer |
| `wasm32-unknown-unknown` | 供 JavaScript 宿主使用的模块   | 通过 `nabi.mjs` 在浏览器和 Node.js 中运行     |

没有哪个目标样样都有：WASI 套接字只有组件才有，WASI 线程只有 preview 1 模块才有，所以服务器程序要按需选择。工具链带有这三个目标的 C 库和运行时，所以构建不需要别的东西；运行则需要相应的运行时。

本章为每个目标构建并运行一个程序，从网页中调用 Nabi，用 WIT 构建一个组件，并列出每个目标缺少的功能。

## 构建

用 `--target` 选择目标，构建会写出一个 `.wasm` 文件：

```text
$ nabi new hello
$ cd hello
$ nabi build --release --target wasm32-wasip2
   Compiling hello (.)
    Building ./target/wasm32-wasip2/release/hello.wasm
    Finished in 0.50s
```

包中的 C 源代码也会为 wasm32 编译（[第 14 章](14-ffi.html)）。循环会用 SIMD128 向量化，当前所有引擎都能运行；要为不支持它的引擎构建，使用 `-C target-feature=-simd128`。

## WASI 程序

带上 `--target` 时，`nabi run`、`nabi test` 和 `nabi bench` 会用 `PATH` 上的 `wasmtime`（[wasmtime.dev](https://wasmtime.dev)）运行模块：

```text
$ nabi run --target wasm32-wasip2
   Compiling hello (.)
    Finished in 0.45s
     Running `target/wasm32-wasip2/debug/hello.wasm`
Hello, world!
```

它们把本机程序拥有的东西交给模块：环境变量、位于 `/` 的文件系统、网络（在 `wasm32-wasip2` 上），以及当前目录，所以相对路径的行为和本机程序一样。用 `NABI_RUNNER` 可以指定其他运行时（[第 16 章](16-tools.html#其他目标)）。

手动运行时，模块只得到运行时允许的东西。没有 `--dir` 时，每个文件都是 `NotFound`；没有 `-S inherit-network` 时，绑定或连接套接字都会失败。

```text
$ wasmtime run target/wasm32-wasip2/release/hello.wasm
Hello, world!
$ wasmtime run --dir . --env LANG=C -S inherit-network -S allow-ip-name-lookup app.wasm notes.txt
```

- `--dir .` 允许访问当前目录，相对路径在其中打开；`--dir data::/data` 把 `data` 作为 `/data` 提供。
- `--env NAME=value` 设置一个变量，`-S inherit-env` 传入全部变量。
- `-S inherit-network` 允许使用套接字，`-S allow-ip-name-lookup` 允许名称查询。
- 程序的参数写在模块之后。

组件和 preview 1 模块都会原样传递程序的退出码。没有 `exit-with-code`（`wasi:cli/exit` 的一部分）的宿主只能从组件得到成功或失败：任何非零退出码到达时都是 1。

### 线程

`wasm32-wasip1-threads` 模块借助 wasi-threads 提案，在共享内存中启动线程。wasmtime 需要开启线程才能运行它们：

```text
$ nabi build --release --target wasm32-wasip1-threads
$ wasmtime run -W threads=y,shared-memory=y -S threads=y target/wasm32-wasip1-threads/release/hello.wasm
Hello, world!
```

wasmtime 在 46 版之后移除了 wasi-threads，46 版也会警告 `-S threads` 即将消失。使用更新的 wasmtime 时，请通过 `NABI_RUNNER` 改用仍能运行这类模块的 WAMR `iwasm` 或 `wasmer`。

## 在浏览器中

`wasm32-unknown-unknown` 模块向宿主请求少数几个 WASI preview 1 函数，由工具链的 JavaScript 宿主 `nabi.mjs` 提供：输出写到控制台，时钟使用 `Date.now` 和 `performance.now`，随机数使用 `crypto.getRandomValues`。其他调用都会失败，所以文件、套接字和进程会抛出 `Unsupported`。

`nabi run --target wasm32-unknown-unknown` 用 `PATH` 上的 `node` 运行模块。`nabi.mjs` 在工具链中，位于 `~/.nabi/toolchains/<version>-<host>/` 下的 `lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs`；把它复制到 `.wasm` 文件旁边。也可以用 Node.js 手动运行：

```text
$ cp ~/.nabi/toolchains/0.1.12-aarch64-apple-darwin/lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs .
$ node nabi.mjs target/wasm32-unknown-unknown/release/hello.wasm
Hello, world!
```

这个模块是一个 reactor：`main` 运行程序，之后模块仍然保持加载，所以 JavaScript 可以调用它导出的函数。用 `#[export_name("..")] pub extern "C" fn` 导出函数：

```nabi
#[export_name("add")]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[export_name("mean")]
pub extern "C" fn mean(n: i32) -> f64 {
    let s = 0.0;
    for i in 0..n { s += i as f64; }
    s / (n as f64)
}

fn main() {
    println("calc is ready");
}
```

```output
calc is ready
```

用 `nabi build --release --target wasm32-unknown-unknown` 构建，把 `calc.wasm` 和 `nabi.mjs` 放在页面旁边，然后加载：

```text
<!doctype html>
<meta charset="utf-8">
<pre id="out"></pre>
<script type="module">
  import { load } from "./nabi.mjs";

  const out = document.getElementById("out");
  const text = new TextDecoder();
  const app = await load(fetch("calc.wasm"), {
    write: (fd, bytes) => { out.textContent += text.decode(bytes); },
  });
  app.main();
  out.textContent += `add(2, 3) = ${app.exports.add(2, 3)}\n`;
  out.textContent += `mean(10) = ${app.exports.mean(10)}\n`;
</script>
```

页面显示 `calc is ready`、`add(2, 3) = 5` 和 `mean(10) = 4.5`。请通过 HTTP 提供页面（例如 `python3 -m http.server`）：浏览器不会为 `file://` 页面获取模块。

`load(wasm, options)` 接受字节、`Response` 或其 promise 形式的模块，返回 `{ exports, main }`；`run(wasm, options)` 加载后立即运行 `main`，并返回其退出码。选项如下：

- `args`：程序的参数，默认为 `["main"]`。
- `env`：环境变量，一个对象；默认为空。
- `write(fd, bytes)`：stdout（1）和 stderr（2）的去处；默认是控制台，一次一行。
- `stdin`：程序读取的字节或文本；默认 stdin 已在末尾。

导出函数接受并返回数字；64 位整数是 `BigInt`。字符串和列表通过模块的内存（`app.exports.memory`）传递。

`main` 运行结束之前页面不会重绘，所以耗时长的程序会让页面卡住：请改在 Web Worker 中运行。浏览器的主线程不能阻塞，所以在那里 `thread::sleep` 和其他等待会空转到时间结束；在 Node.js 中，以及在跨源隔离（cross-origin isolated）页面的 Worker 中，它们用 `Atomics.wait` 阻塞。

### 包中的 JavaScript

包可以自带其 Nabi 代码调用的 JavaScript。在包的 `nabi.nabion` 中列出这些模块：

```nabion
Package {
    name: "canvas",
    version: "0.1.0",
    js: { modules: ["js/canvas.mjs"] },
}
```

文件名就是导入模块：`js/canvas.mjs` 提供 `#[link(wasm_import_module = "canvas")]` 块中的函数。对 Nabi 来说，它们是接受并返回数字的 `extern "C"` 函数：

```nabi norun
#[link(wasm_import_module = "canvas")]
extern "C" {
    fn make(w: u32, h: u32) -> u32;
    fn area(c: u32) -> u32;
    fn title(c: u32, s: str, n: usize);
    fn drop(c: u32);
}

pub fn demo() {
    let c = unsafe { make(3, 4) };
    let s = "hello";
    unsafe { title(c, s, s.len()) };
    println(f"area {unsafe { area(c) }}");
    unsafe { drop(c) };
}
```

模块的默认导出接收程序的上下文，并返回这些函数。JS 对象以句柄的形式传给 Nabi，即 `Handles` 表中的一个 `u32`；字符串或结构体以指向模块内存的指针传递，由上下文读取：

```js
export default function (nabi) {
  const canvases = nabi.handles();
  return {
    make: (w, h) => canvases.add({ w, h }),
    area: (c) => canvases.get(c).w * canvases.get(c).h,
    title: (c, p, n) => console.log(`title ${nabi.string(p, n)} on ${c}`),
    drop: (c) => canvases.drop(c),
  };
}
```

当依赖该包的程序为 `wasm32-unknown-unknown` 构建时，`nabi build` 把模块复制到 `.wasm` 文件旁边的 `js/canvas.mjs`，并在那里写入导入所有包的模块的 `app.glue.mjs`。`nabi run` 和 `node nabi.mjs app.wasm` 会自行加载它；页面则把它传给 `run` 或 `load`：

```text
<script type="module">
  import { run } from "./nabi.mjs";
  import glue from "./app.glue.mjs";
  await run(fetch("app.wasm"), { glue });
</script>
```

要回调程序，JavaScript 调用程序的某个导出：`nabi.exports.on_click(x, y)` 运行 `#[export_name("on_click")] extern "C" fn on_click(x: i32, y: i32)`。`nabi publish` 会检查这些模块是否已提交，所以包的使用者能拿到它们。

## 组件与 WIT

`wasm32-wasip2` 构建的是一个组件：它的导入和导出是用 WIT（WebAssembly Interface Types）编写的类型化接口。字符串、列表、record、variant 和 resource 都能原样传递，所以用 Nabi 编写的组件无需手写胶水代码，就能调用用 Rust、Go、Python 或 JavaScript 编写的组件，或为它们提供服务。

`ffi::wit::export` 读取一个 `.wit` 文件，`#[wit::export]` 标记实现它的函数。这里 `src/greeter.wit` 声明了一个 world：

```text
package example:greeter;

world greeter {
    export greet: func(who: string) -> string;
    export add: func(a: s32, b: s32) -> s32;
}
```

`src/main.nabi` 实现它：

```nabi norun
ffi::wit::export { "greeter.wit" }

#[wit::export]
fn greet(who: str) -> str {
    f"hello, {who}"
}

#[wit::export]
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

路径相对于源文件。WIT 名称会变成 Nabi 名称：类型用 PascalCase，函数和字段用 snake_case。导出 WIT、却既没有 `main` 也没有顶层语句的包是一个 reactor，即一组导出，没有用来启动的 `wasi:cli/run`；有 `main` 的则是同时带有导出的程序。wasmtime 用 `--invoke` 调用导出：

```text
$ nabi build --release --target wasm32-wasip2
$ wasmtime run --invoke 'greet("you")' target/wasm32-wasip2/release/greeter.wasm
"hello, you"
$ wasmtime run --invoke 'add(2, 3)' target/wasm32-wasip2/release/greeter.wasm
5
```

`ffi::wit::import` 方向相反：它把 world 导入的接口变成可以调用的 Nabi 模块。包目录中放 world，其 `deps/` 中放它用到的包。这个例子导入 WASI 的随机数，每个 WASI 运行时都提供它；`src/wit/dice.wit`：

```text
package example:dice;

world dice {
    import wasi:random/random@0.2.0;
}
```

以及 `src/wit/deps/random.wit`，即程序调用的那部分 WASI 接口：

```text
package wasi:random@0.2.0;

interface random {
    get-random-u64: func() -> u64;
}
```

```nabi norun
ffi::wit::import { "wit" }

use wasi::random::random;

let roll = random::get_random_u64() % 6 + 1;
println(f"rolled {roll}");
```

```text
$ nabi build --release --target wasm32-wasip2
$ wasmtime run target/wasm32-wasip2/release/dice.wasm
rolled 4
```

绑定放在 `ns::pkg::iface` 之下，这里是 `wasi::random::random`。运行时不提供的接口来自另一个组件，用 `wac plug` 这样的组合工具与本组件连接起来。

在 WIT 中，`option<T>` 是 `T?`，`result<T, E>` 是 `throws (E)` 的函数，`list<T>` 是 `List<T>`，`string` 是 `str`，`record` 是结构体，`variant` 和 `enum` 是枚举，resource 是由 `using` 或 `Drop` 释放的句柄；`async func` 是 `async fn`。完整的对应关系见规范的 [WIT 一章](../spec/refs-standard-libraries/100-bare/108-wit.html)。WIT 需要组件，所以在其他目标上 `ffi::wit` 会让构建停止：

```text
$ nabi build
error[E0128]: `ffi::wit` builds a WebAssembly component: it needs `--target wasm32-wasip2` (or another component target), not aarch64-apple-darwin
```

## 每个目标缺少的功能

使用文件、套接字、线程或进程的程序在每个目标上都能构建；目标做不到的事在运行时以 `Unsupported` 失败，所以程序可以检查后继续运行。

|          | `wasm32-wasip2`                | `wasm32-wasip1-threads`                          | 浏览器                         |
| -------- | ------------------------------ | ------------------------------------------------ | ------------------------------ |
| 文件     | 运行时允许的部分               | 运行时允许的部分                                 | 无                             |
| 套接字   | 有（`std::net`），需运行时允许 | 仅宿主传入的监听器（`TcpListener::inherited()`） | 无；从 JavaScript 调用 `fetch` |
| 线程     | 一个                           | 有                                               | 一个                           |
| 进程     | 无                             | 无                                               | 无                             |
| 环境变量 | 运行时传入的                   | 运行时传入的                                     | `env` 给出的                   |
| 时区     | 获准时使用宿主的 tz 数据库     | 获准时使用宿主的 tz 数据库                       | UTC 和固定偏移                 |

只有一个线程时，`thread::spawn` 会 panic，`thread::Builder::spawn` 抛出 `Unsupported`；`par::map` 和异步任务仍然可用，在那唯一的线程上运行。在 wasm 上 `Command` 处处都抛出 `Unsupported`，也无法在运行时加载代码：插件和热重载只用于本机目标。要为 wasm 构建不同的代码，检查 `target_family = "wasm"`，区分 WASI 和浏览器则检查 `target_os = "wasi"` 和 `target_os = "unknown"`（[第 17 章](17-conditional-compilation.html)）。

## 小结

- `--target wasm32-wasip2` 构建组件，`wasm32-wasip1-threads` 构建带线程的模块，`wasm32-unknown-unknown` 构建供浏览器使用的模块。
- `nabi run`、`nabi test` 和 `nabi bench` 用 wasmtime 或 node 运行它们；手动运行时，用 `--dir` 允许文件访问，用 `-S inherit-network` 允许网络。
- 在浏览器中，`nabi.mjs` 加载模块；`main` 运行程序，导出的 `extern "C"` 函数之后仍可调用。
- 包在 `js: { modules }` 中附带其 `wasm_import_module` extern 所需的 JavaScript；构建把它复制到模块旁边，并生成 `<name>.glue.mjs`。
- `ffi::wit::export` 和 `ffi::wit::import` 读取 WIT 文件，生成类型化的组件接口。
- 有些目标缺少文件、套接字、线程或进程；这类调用会抛出 `Unsupported`。

## 延伸阅读

- 规范：[平台目标](../spec/refs-lang/000-meta/006-platform-targets.html#webassembly)、[目标可用性](../spec/refs-standard-libraries/300-std/index.html#目标可用性)、[WIT](../spec/refs-standard-libraries/100-bare/108-wit.html)、[包的 JS 胶水代码](../spec/refs-standard-libraries/300-std/317-js.html#包的-js-胶水代码)
- 运行器与其他目标：[16. 工具](16-tools.html#其他目标)
- 调用 C 与导出函数：[14. FFI 基础](14-ffi.html)
- 下一章：[30. Android](30-android.html)
