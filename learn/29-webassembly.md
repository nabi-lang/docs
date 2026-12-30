# 29. WebAssembly

Nabi builds WebAssembly for three targets. Two run outside a browser, under a WASI runtime such as wasmtime; WASI is the system interface such a runtime gives a module, for files, clocks, sockets and the like. The third runs in a browser, or in Node.js, through a small JavaScript host that comes with the toolchain.

| Target                   | Builds                                   | Runs under                                    |
| ------------------------ | ---------------------------------------- | --------------------------------------------- |
| `wasm32-wasip2`          | a WASI preview 2 component, with sockets | wasmtime and other component runtimes         |
| `wasm32-wasip1-threads`  | a WASI preview 1 module with threads     | wasmtime 46 and earlier, WAMR's iwasm, wasmer |
| `wasm32-unknown-unknown` | a module for a JavaScript host           | browsers and Node.js, through `nabi.mjs`      |

No target has it all: WASI sockets come only with components, and WASI threads only with preview 1 modules, so a server program picks the one it needs. The toolchain ships the C library and runtime of all three, so a build needs nothing else; running one needs the runtime.

This chapter builds and runs a program for each target, calls Nabi from a web page, builds a component with WIT, and lists what each target leaves out.

## Building

`--target` picks the target, and the build writes a `.wasm` file:

```text
$ nabi new hello
$ cd hello
$ nabi build --release --target wasm32-wasip2
   Compiling hello (.)
    Building ./target/wasm32-wasip2/release/hello.wasm
    Finished in 0.50s
```

The package's C sources compile for wasm32 too ([chapter 14](14-ffi.html)). Loops are vectorized with SIMD128, which every current engine runs; `-C target-feature=-simd128` builds for one that lacks it.

## WASI programs

With `--target`, `nabi run`, `nabi test` and `nabi bench` run the module under `wasmtime` from `PATH` ([wasmtime.dev](https://wasmtime.dev)):

```text
$ nabi run --target wasm32-wasip2
   Compiling hello (.)
    Finished in 0.45s
     Running `target/wasm32-wasip2/debug/hello.wasm`
Hello, world!
```

They give the module what a native program has: the environment, the file system at `/`, the network (on `wasm32-wasip2`), and the current directory, so relative paths work as they do natively. `NABI_RUNNER` names another runtime ([chapter 16](16-tools.html#other-targets)).

Run by hand, a module gets only what the runtime grants it. Without `--dir`, every file is `NotFound`; without `-S inherit-network`, binding or connecting a socket fails.

```text
$ wasmtime run target/wasm32-wasip2/release/hello.wasm
Hello, world!
$ wasmtime run --dir . --env LANG=C -S inherit-network -S allow-ip-name-lookup app.wasm notes.txt
```

- `--dir .` grants the current directory, and relative paths open in it; `--dir data::/data` grants `data` as `/data`.
- `--env NAME=value` sets one variable, `-S inherit-env` passes them all.
- `-S inherit-network` allows sockets, `-S allow-ip-name-lookup` name lookups.
- Arguments for the program come after the module.

A component and a preview 1 module both pass the program's exit code on. A host without `exit-with-code` (part of `wasi:cli/exit`) gets only success or failure from a component: any nonzero code reaches it as 1.

### Threads

`wasm32-wasip1-threads` modules start threads in shared memory, with the wasi-threads proposal. wasmtime runs them with threads turned on:

```text
$ nabi build --release --target wasm32-wasip1-threads
$ wasmtime run -W threads=y,shared-memory=y -S threads=y target/wasm32-wasip1-threads/release/hello.wasm
Hello, world!
```

wasmtime removed wasi-threads after version 46, and 46 warns that `-S threads` is going away. With a later wasmtime, use WAMR's `iwasm` or `wasmer`, which still run these modules, through `NABI_RUNNER`.

## In the browser

A `wasm32-unknown-unknown` module asks its host for a few WASI preview 1 functions, and `nabi.mjs`, the toolchain's JavaScript host, provides them: output goes to the console, clocks to `Date.now` and `performance.now`, random numbers to `crypto.getRandomValues`. Every other call fails, so files, sockets and processes throw `Unsupported`.

`nabi run --target wasm32-unknown-unknown` runs the module with `node` from `PATH`. `nabi.mjs` is in the toolchain, at `lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs` under `~/.nabi/toolchains/<version>-<host>/`; copy it beside the `.wasm` file. Node.js runs it by hand too:

```text
$ cp ~/.nabi/toolchains/0.1.12-aarch64-apple-darwin/lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs .
$ node nabi.mjs target/wasm32-unknown-unknown/release/hello.wasm
Hello, world!
```

The module is a reactor: `main` runs the program, and the module stays loaded after it, so JavaScript can call the functions it exports. Export one with `#[export_name("..")] pub extern "C" fn`:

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

Build it with `nabi build --release --target wasm32-unknown-unknown`, put `calc.wasm` and `nabi.mjs` next to a page, and load it:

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

The page shows `calc is ready`, `add(2, 3) = 5` and `mean(10) = 4.5`. Serve it over HTTP (`python3 -m http.server`, say): a browser does not fetch modules from `file://` pages.

`load(wasm, options)` takes the module as bytes, a `Response` or a promise of one, and returns `{ exports, main }`; `run(wasm, options)` loads and runs `main` at once and gives its exit code. The options:

- `args`: the program's arguments, `["main"]` by default.
- `env`: the environment, an object; empty by default.
- `write(fd, bytes)`: where stdout (1) and stderr (2) go; by default the console, a line at a time.
- `stdin`: bytes or text the program reads; by default stdin is at its end.

Exported functions take and return numbers; 64-bit integers are `BigInt`s. Strings and lists cross through the module's memory (`app.exports.memory`).

`main` runs to its end before the page draws again, so a long program freezes the page: run it in a Web Worker instead. A browser's main thread cannot block, so there `thread::sleep` and other waits spin until their time is up; in Node.js, and in a Worker of a cross-origin isolated page, they block with `Atomics.wait`.

### JavaScript in a package

A package can bring the JavaScript its Nabi code calls. List the modules in its `nabi.nabion`:

```nabion
Package {
    name: "canvas",
    version: "0.1.0",
    js: { modules: ["js/canvas.mjs"] },
}
```

The file name is the import module: `js/canvas.mjs` provides the functions of `#[link(wasm_import_module = "canvas")]` blocks. To Nabi they are `extern "C"` functions that take and return numbers:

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

The module's default export receives the program's context and returns the functions. A JS object goes to Nabi as a handle, a `u32` from a `Handles` table; a string or a struct as a pointer into the module's memory, which the context reads:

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

When a program that depends on the package is built for `wasm32-unknown-unknown`, `nabi build` copies the module to `js/canvas.mjs` beside the `.wasm` file and writes `app.glue.mjs` there, which imports the modules of every package. `nabi run` and `node nabi.mjs app.wasm` load it on their own; a page passes it to `run` or `load`:

```text
<script type="module">
  import { run } from "./nabi.mjs";
  import glue from "./app.glue.mjs";
  await run(fetch("app.wasm"), { glue });
</script>
```

To call back into the program, the JavaScript calls one of its exports: `nabi.exports.on_click(x, y)` runs `#[export_name("on_click")] extern "C" fn on_click(x: i32, y: i32)`. `nabi publish` checks that the modules are committed, so the package's users get them.

## Components and WIT

A `wasm32-wasip2` build is a component: its imports and exports are typed interfaces, written in WIT (WebAssembly Interface Types). Strings, lists, records, variants and resources cross as they are, so a component from Nabi can call or serve one from Rust, Go, Python or JavaScript without hand-written glue.

`ffi::wit::export` reads a `.wit` file, and `#[wit::export]` marks the functions that implement it. Here `src/greeter.wit` declares a world:

```text
package example:greeter;

world greeter {
    export greet: func(who: string) -> string;
    export add: func(a: s32, b: s32) -> s32;
}
```

and `src/main.nabi` implements it:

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

The path is relative to the source file. WIT names become Nabi names: types in PascalCase, functions and fields in snake_case. A package that exports WIT and has no `main` and no top-level statements is a reactor, a library of exports with no `wasi:cli/run` to start; one with `main` is a program that also exports. wasmtime calls an export with `--invoke`:

```text
$ nabi build --release --target wasm32-wasip2
$ wasmtime run --invoke 'greet("you")' target/wasm32-wasip2/release/greeter.wasm
"hello, you"
$ wasmtime run --invoke 'add(2, 3)' target/wasm32-wasip2/release/greeter.wasm
5
```

`ffi::wit::import` goes the other way: it turns the interfaces a world imports into Nabi modules to call. A package directory holds the world, and its `deps/` the packages it uses. This one imports WASI's random numbers, which every WASI runtime provides; `src/wit/dice.wit`:

```text
package example:dice;

world dice {
    import wasi:random/random@0.2.0;
}
```

and `src/wit/deps/random.wit`, the part of WASI's interface the program calls:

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

The bindings go under `ns::pkg::iface`, here `wasi::random::random`. An interface the runtime does not provide comes from another component, joined to this one with a composition tool such as `wac plug`.

In WIT, `option<T>` is `T?`, `result<T, E>` a function that `throws (E)`, `list<T>` a `List<T>`, `string` a `str`, a `record` a struct, `variant` and `enum` an enum, and a resource a handle that `using` or `Drop` releases; an `async func` is an `async fn`. The [WIT chapter](../spec/refs-standard-libraries/100-bare/108-wit.html) of the specification has the whole mapping. WIT needs a component, so on any other target `ffi::wit` stops the build:

```text
$ nabi build
error[E0128]: `ffi::wit` builds a WebAssembly component: it needs `--target wasm32-wasip2` (or another component target), not aarch64-apple-darwin
```

## What each target leaves out

Programs that use files, sockets, threads or processes still build for every target; what a target cannot do fails at run time with `Unsupported`, so a program can check for it and carry on.

|             | `wasm32-wasip2`                                | `wasm32-wasip1-threads`                                        | browser                            |
| ----------- | ---------------------------------------------- | -------------------------------------------------------------- | ---------------------------------- |
| Files       | what the runtime grants                        | what the runtime grants                                        | none                               |
| Sockets     | yes (`std::net`), when the runtime allows them | only listeners the host passes in (`TcpListener::inherited()`) | none; call `fetch` from JavaScript |
| Threads     | one                                            | yes                                                            | one                                |
| Processes   | none                                           | none                                                           | none                               |
| Environment | what the runtime passes                        | what the runtime passes                                        | what `env` gives                   |
| Time zones  | the host's tz database, when granted           | the host's tz database, when granted                           | UTC and fixed offsets              |

On one thread, `thread::spawn` panics and `thread::Builder::spawn` throws `Unsupported`; `par::map` and async tasks still work, running on that one thread. `Command` throws `Unsupported` everywhere on wasm, and nothing loads code at run time: plugins and hot reload are for native targets. To build different code for wasm, test `target_family = "wasm"`, or `target_os = "wasi"` and `target_os = "unknown"` for WASI and the browser ([chapter 17](17-conditional-compilation.html)).

## Summary

- `--target wasm32-wasip2` builds a component, `wasm32-wasip1-threads` a module with threads, `wasm32-unknown-unknown` a module for the browser.
- `nabi run`, `nabi test` and `nabi bench` run them under wasmtime or node; by hand, grant files with `--dir` and the network with `-S inherit-network`.
- In the browser, `nabi.mjs` loads the module; `main` runs the program and exported `extern "C"` functions stay callable.
- A package ships JavaScript for its `wasm_import_module` externs in `js: { modules }`; the build copies it beside the module with `<name>.glue.mjs`.
- `ffi::wit::export` and `ffi::wit::import` read WIT files and make typed component interfaces.
- Files, sockets, threads and processes are missing on some targets; such calls throw `Unsupported`.

## Further reading

- Spec: [Platform targets](../spec/refs-lang/000-meta/006-platform-targets.html#webassembly), [Target availability](../spec/refs-standard-libraries/300-std/index.html#target-availability), [WIT](../spec/refs-standard-libraries/100-bare/108-wit.html), [Package JS glue](../spec/refs-standard-libraries/300-std/317-js.html#package-js-glue)
- Runners and other targets: [16. Tools](16-tools.html#other-targets)
- Calling C and exporting functions: [14. FFI Basics](14-ffi.html)
- Next chapter: [30. Android](30-android.html)
