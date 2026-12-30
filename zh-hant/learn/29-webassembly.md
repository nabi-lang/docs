# 29. WebAssembly

Nabi 可以為三個目標建置 WebAssembly。其中兩個在瀏覽器之外、在 wasmtime 這類 WASI 執行環境中執行；WASI 是這類執行環境提供給模組的系統介面，涵蓋檔案、時鐘、通訊端等。第三個透過工具鏈附帶的小型 JavaScript 宿主，在瀏覽器或 Node.js 中執行。

| 目標                     | 建置結果                         | 執行環境                                      |
| ------------------------ | -------------------------------- | --------------------------------------------- |
| `wasm32-wasip2`          | 具備通訊端的 WASI preview 2 元件 | wasmtime 及其他元件執行環境                   |
| `wasm32-wasip1-threads`  | 具備執行緒的 WASI preview 1 模組 | wasmtime 46 及更早版本、WAMR 的 iwasm、wasmer |
| `wasm32-unknown-unknown` | 給 JavaScript 宿主使用的模組     | 透過 `nabi.mjs` 在瀏覽器與 Node.js 中執行     |

沒有哪個目標樣樣俱全：WASI 通訊端只有元件才有，WASI 執行緒只有 preview 1 模組才有，所以伺服器程式要依需求選擇。工具鏈附有這三個目標的 C 函式庫與執行環境，所以建置不需要其他東西；執行則需要對應的執行環境。

本章為每個目標建置並執行一個程式，從網頁呼叫 Nabi，用 WIT 建置一個元件，並列出每個目標缺少的功能。

## 建置

用 `--target` 選擇目標，建置會寫出一個 `.wasm` 檔案：

```text
$ nabi new hello
$ cd hello
$ nabi build --release --target wasm32-wasip2
   Compiling hello (.)
    Building ./target/wasm32-wasip2/release/hello.wasm
    Finished in 0.50s
```

套件中的 C 原始檔也會為 wasm32 編譯（[第 14 章](14-ffi.html)）。迴圈會以 SIMD128 向量化，目前所有引擎都能執行；要為不支援它的引擎建置，請使用 `-C target-feature=-simd128`。

## WASI 程式

搭配 `--target` 時，`nabi run`、`nabi test` 和 `nabi bench` 會用 `PATH` 上的 `wasmtime`（[wasmtime.dev](https://wasmtime.dev)）執行模組：

```text
$ nabi run --target wasm32-wasip2
   Compiling hello (.)
    Finished in 0.45s
     Running `target/wasm32-wasip2/debug/hello.wasm`
Hello, world!
```

它們把原生程式擁有的東西交給模組：環境變數、位於 `/` 的檔案系統、網路（在 `wasm32-wasip2` 上），以及目前目錄，所以相對路徑的行為和原生程式一樣。用 `NABI_RUNNER` 可以指定其他執行環境（[第 16 章](16-tools.html#其他目標)）。

手動執行時，模組只會得到執行環境允許的東西。沒有 `--dir` 時，每個檔案都是 `NotFound`；沒有 `-S inherit-network` 時，繫結或連線通訊端都會失敗。

```text
$ wasmtime run target/wasm32-wasip2/release/hello.wasm
Hello, world!
$ wasmtime run --dir . --env LANG=C -S inherit-network -S allow-ip-name-lookup app.wasm notes.txt
```

- `--dir .` 允許存取目前目錄，相對路徑在其中開啟；`--dir data::/data` 把 `data` 以 `/data` 提供。
- `--env NAME=value` 設定一個變數，`-S inherit-env` 傳入全部變數。
- `-S inherit-network` 允許使用通訊端，`-S allow-ip-name-lookup` 允許名稱查詢。
- 程式的引數寫在模組之後。

元件與 preview 1 模組都會原樣傳遞程式的結束碼。沒有 `exit-with-code`（`wasi:cli/exit` 的一部分）的宿主只能從元件得到成功或失敗：任何非零的結束碼到達時都是 1。

### 執行緒

`wasm32-wasip1-threads` 模組藉由 wasi-threads 提案，在共用記憶體中啟動執行緒。wasmtime 必須開啟執行緒才能執行它們：

```text
$ nabi build --release --target wasm32-wasip1-threads
$ wasmtime run -W threads=y,shared-memory=y -S threads=y target/wasm32-wasip1-threads/release/hello.wasm
Hello, world!
```

wasmtime 在 46 版之後移除了 wasi-threads，46 版也會警告 `-S threads` 即將消失。使用更新的 wasmtime 時，請透過 `NABI_RUNNER` 改用仍能執行這類模組的 WAMR `iwasm` 或 `wasmer`。

## 在瀏覽器中

`wasm32-unknown-unknown` 模組向宿主要求少數幾個 WASI preview 1 函式，由工具鏈的 JavaScript 宿主 `nabi.mjs` 提供：輸出寫到主控台，時鐘使用 `Date.now` 和 `performance.now`，亂數使用 `crypto.getRandomValues`。其他呼叫都會失敗，所以檔案、通訊端與行程會擲回 `Unsupported`。

`nabi run --target wasm32-unknown-unknown` 用 `PATH` 上的 `node` 執行模組。`nabi.mjs` 在工具鏈中，位於 `~/.nabi/toolchains/<version>-<host>/` 下的 `lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs`；把它複製到 `.wasm` 檔案旁邊。也可以用 Node.js 手動執行：

```text
$ cp ~/.nabi/toolchains/0.1.12-aarch64-apple-darwin/lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs .
$ node nabi.mjs target/wasm32-unknown-unknown/release/hello.wasm
Hello, world!
```

這個模組是一個 reactor：`main` 執行程式，之後模組仍保持載入，所以 JavaScript 可以呼叫它匯出的函式。用 `#[export_name("..")] pub extern "C" fn` 匯出函式：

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

用 `nabi build --release --target wasm32-unknown-unknown` 建置，把 `calc.wasm` 和 `nabi.mjs` 放在頁面旁邊，然後載入：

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

頁面會顯示 `calc is ready`、`add(2, 3) = 5` 和 `mean(10) = 4.5`。請透過 HTTP 提供頁面（例如 `python3 -m http.server`）：瀏覽器不會為 `file://` 頁面取得模組。

`load(wasm, options)` 接受位元組、`Response` 或其 promise 形式的模組，回傳 `{ exports, main }`；`run(wasm, options)` 載入後立即執行 `main`，並回傳它的結束碼。選項如下：

- `args`：程式的引數，預設為 `["main"]`。
- `env`：環境變數，一個物件；預設為空。
- `write(fd, bytes)`：stdout（1）與 stderr（2）的去處；預設是主控台，一次一行。
- `stdin`：程式讀取的位元組或文字；預設 stdin 已在結尾。

匯出的函式接受並回傳數字；64 位元整數是 `BigInt`。字串與串列透過模組的記憶體（`app.exports.memory`）傳遞。

`main` 執行結束之前頁面不會重繪，所以耗時的程式會讓頁面卡住：請改在 Web Worker 中執行。瀏覽器的主執行緒不能阻塞，所以在那裡 `thread::sleep` 和其他等待會空轉到時間結束；在 Node.js 中，以及在跨來源隔離（cross-origin isolated）頁面的 Worker 中，它們會用 `Atomics.wait` 阻塞。

### 套件中的 JavaScript

套件可以自帶其 Nabi 程式碼所呼叫的 JavaScript。在套件的 `nabi.nabion` 中列出這些模組：

```nabion
Package {
    name: "canvas",
    version: "0.1.0",
    js: { modules: ["js/canvas.mjs"] },
}
```

檔案名稱就是匯入模組：`js/canvas.mjs` 提供 `#[link(wasm_import_module = "canvas")]` 區塊中的函式。對 Nabi 而言，它們是接受並回傳數字的 `extern "C"` 函式：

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

模組的預設匯出接收程式的上下文，並回傳這些函式。JS 物件以控制代碼的形式傳給 Nabi，即 `Handles` 表中的一個 `u32`；字串或結構以指向模組記憶體的指標傳遞，由上下文讀取：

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

當相依於該套件的程式為 `wasm32-unknown-unknown` 建置時，`nabi build` 把模組複製到 `.wasm` 檔案旁邊的 `js/canvas.mjs`，並在那裡寫入匯入所有套件之模組的 `app.glue.mjs`。`nabi run` 與 `node nabi.mjs app.wasm` 會自行載入它；頁面則把它傳給 `run` 或 `load`：

```text
<script type="module">
  import { run } from "./nabi.mjs";
  import glue from "./app.glue.mjs";
  await run(fetch("app.wasm"), { glue });
</script>
```

要回呼程式，JavaScript 呼叫程式的某個匯出：`nabi.exports.on_click(x, y)` 執行 `#[export_name("on_click")] extern "C" fn on_click(x: i32, y: i32)`。`nabi publish` 會檢查這些模組是否已提交，因此套件的使用者能取得它們。

## 元件與 WIT

`wasm32-wasip2` 建置出的是一個元件：它的匯入與匯出是以 WIT（WebAssembly Interface Types）撰寫的具型別介面。字串、串列、record、variant 與 resource 都能原樣傳遞，所以用 Nabi 撰寫的元件不需手寫黏合程式碼，就能呼叫以 Rust、Go、Python 或 JavaScript 撰寫的元件，或為它們提供服務。

`ffi::wit::export` 讀取一個 `.wit` 檔案，`#[wit::export]` 標記實作它的函式。這裡 `src/greeter.wit` 宣告了一個 world：

```text
package example:greeter;

world greeter {
    export greet: func(who: string) -> string;
    export add: func(a: s32, b: s32) -> s32;
}
```

`src/main.nabi` 實作它：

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

路徑相對於原始檔。WIT 名稱會變成 Nabi 名稱：型別用 PascalCase，函式與欄位用 snake_case。匯出 WIT、卻既沒有 `main` 也沒有頂層陳述式的套件是一個 reactor，也就是一組匯出，沒有用來啟動的 `wasi:cli/run`；有 `main` 的則是同時具備匯出的程式。wasmtime 用 `--invoke` 呼叫匯出：

```text
$ nabi build --release --target wasm32-wasip2
$ wasmtime run --invoke 'greet("you")' target/wasm32-wasip2/release/greeter.wasm
"hello, you"
$ wasmtime run --invoke 'add(2, 3)' target/wasm32-wasip2/release/greeter.wasm
5
```

`ffi::wit::import` 方向相反：它把 world 匯入的介面變成可以呼叫的 Nabi 模組。套件目錄中放 world，其 `deps/` 中放它用到的套件。這個例子匯入 WASI 的亂數，每個 WASI 執行環境都提供它；`src/wit/dice.wit`：

```text
package example:dice;

world dice {
    import wasi:random/random@0.2.0;
}
```

以及 `src/wit/deps/random.wit`，也就是程式呼叫的那部分 WASI 介面：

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

繫結放在 `ns::pkg::iface` 之下，這裡是 `wasi::random::random`。執行環境不提供的介面來自另一個元件，以 `wac plug` 這類組合工具與本元件連接。

在 WIT 中，`option<T>` 是 `T?`，`result<T, E>` 是 `throws (E)` 的函式，`list<T>` 是 `List<T>`，`string` 是 `str`，`record` 是結構，`variant` 與 `enum` 是列舉，resource 是由 `using` 或 `Drop` 釋放的控制代碼；`async func` 是 `async fn`。完整的對應關係請見規格的 [WIT 一章](../spec/refs-standard-libraries/100-bare/108-wit.html)。WIT 需要元件，所以在其他目標上 `ffi::wit` 會讓建置停止：

```text
$ nabi build
error[E0128]: `ffi::wit` builds a WebAssembly component: it needs `--target wasm32-wasip2` (or another component target), not aarch64-apple-darwin
```

## 每個目標缺少的功能

使用檔案、通訊端、執行緒或行程的程式在每個目標上都能建置；目標做不到的事會在執行時以 `Unsupported` 失敗，所以程式可以檢查後繼續執行。

|          | `wasm32-wasip2`                    | `wasm32-wasip1-threads`                          | 瀏覽器                         |
| -------- | ---------------------------------- | ------------------------------------------------ | ------------------------------ |
| 檔案     | 執行環境允許的部分                 | 執行環境允許的部分                               | 無                             |
| 通訊端   | 有（`std::net`），須經執行環境允許 | 僅宿主傳入的監聽器（`TcpListener::inherited()`） | 無；從 JavaScript 呼叫 `fetch` |
| 執行緒   | 一個                               | 有                                               | 一個                           |
| 行程     | 無                                 | 無                                               | 無                             |
| 環境變數 | 執行環境傳入的                     | 執行環境傳入的                                   | `env` 給出的                   |
| 時區     | 獲准時使用宿主的 tz 資料庫         | 獲准時使用宿主的 tz 資料庫                       | UTC 與固定偏移                 |

只有一個執行緒時，`thread::spawn` 會 panic，`thread::Builder::spawn` 擲回 `Unsupported`；`par::map` 和非同步任務仍可使用，在那唯一的執行緒上執行。在 wasm 上 `Command` 一律擲回 `Unsupported`，也無法在執行時載入程式碼：外掛與熱重載只適用於原生目標。要為 wasm 建置不同的程式碼，請檢查 `target_family = "wasm"`，區分 WASI 與瀏覽器則檢查 `target_os = "wasi"` 和 `target_os = "unknown"`（[第 17 章](17-conditional-compilation.html)）。

## 小結

- `--target wasm32-wasip2` 建置元件，`wasm32-wasip1-threads` 建置具備執行緒的模組，`wasm32-unknown-unknown` 建置給瀏覽器使用的模組。
- `nabi run`、`nabi test` 和 `nabi bench` 用 wasmtime 或 node 執行它們；手動執行時，用 `--dir` 允許檔案存取，用 `-S inherit-network` 允許網路。
- 在瀏覽器中，`nabi.mjs` 載入模組；`main` 執行程式，匯出的 `extern "C"` 函式之後仍可呼叫。
- 套件在 `js: { modules }` 中附帶其 `wasm_import_module` extern 所需的 JavaScript；建置把它複製到模組旁邊，並產生 `<name>.glue.mjs`。
- `ffi::wit::export` 與 `ffi::wit::import` 讀取 WIT 檔案，產生具型別的元件介面。
- 有些目標缺少檔案、通訊端、執行緒或行程；這類呼叫會擲回 `Unsupported`。

## 延伸閱讀

- 規格：[平台目標](../spec/refs-lang/000-meta/006-platform-targets.html#webassembly)、[目標可用性](../spec/refs-standard-libraries/300-std/index.html#目標可用性)、[WIT](../spec/refs-standard-libraries/100-bare/108-wit.html)、[套件的 JS 黏合程式碼](../spec/refs-standard-libraries/300-std/317-js.html#套件的-js-黏合程式碼)
- 執行器與其他目標：[16. 工具](16-tools.html#其他目標)
- 呼叫 C 與匯出函式：[14. FFI 基礎](14-ffi.html)
- 下一章：[30. Android](30-android.html)
