# 29. WebAssembly

Nabi는 세 가지 타깃으로 WebAssembly를 빌드합니다. 둘은 브라우저 밖에서 wasmtime 같은 WASI 런타임 아래에서 돕니다. WASI는 그런 런타임이 모듈에 주는 시스템 인터페이스로, 파일, 시계, 소켓 같은 것을 다룹니다. 나머지 하나는 toolchain에 들어 있는 작은 JavaScript 호스트를 거쳐 브라우저나 Node.js에서 돕니다.

| 타깃                     | 빌드 결과                           | 실행 환경                              |
| ------------------------ | ----------------------------------- | -------------------------------------- |
| `wasm32-wasip2`          | 소켓이 있는 WASI preview 2 컴포넌트 | wasmtime과 그 밖의 컴포넌트 런타임     |
| `wasm32-wasip1-threads`  | 스레드가 있는 WASI preview 1 모듈   | wasmtime 46 이하, WAMR의 iwasm, wasmer |
| `wasm32-unknown-unknown` | JavaScript 호스트용 모듈            | `nabi.mjs`를 거쳐 브라우저와 Node.js   |

모든 것을 갖춘 타깃은 없습니다. WASI 소켓은 컴포넌트에만, WASI 스레드는 preview 1 모듈에만 있으므로 서버 프로그램은 필요한 쪽을 고릅니다. toolchain에 세 타깃의 C 라이브러리와 런타임이 모두 들어 있어서 빌드에는 다른 것이 필요 없고, 실행에는 런타임이 필요합니다.

이 장에서는 타깃마다 프로그램을 빌드해 실행하고, 웹 페이지에서 Nabi를 부르고, WIT로 컴포넌트를 만들고, 타깃마다 빠지는 것을 정리합니다.

## 빌드

`--target`으로 타깃을 고르면 빌드가 `.wasm` 파일을 씁니다.

```text
$ nabi new hello
$ cd hello
$ nabi build --release --target wasm32-wasip2
   Compiling hello (.)
    Building ./target/wasm32-wasip2/release/hello.wasm
    Finished in 0.50s
```

패키지의 C 소스도 wasm32용으로 컴파일됩니다([14장](14-ffi.html)). 반복문은 SIMD128로 벡터화되며 요즘 엔진은 모두 이를 실행합니다. SIMD128이 없는 엔진용으로는 `-C target-feature=-simd128`로 빌드합니다.

## WASI 프로그램

`--target`을 주면 `nabi run`, `nabi test`, `nabi bench`는 `PATH`에 있는 `wasmtime`([wasmtime.dev](https://wasmtime.dev))으로 모듈을 실행합니다.

```text
$ nabi run --target wasm32-wasip2
   Compiling hello (.)
    Finished in 0.45s
     Running `target/wasm32-wasip2/debug/hello.wasm`
Hello, world!
```

이 명령들은 네이티브 프로그램이 가진 것을 모듈에 줍니다. 환경 변수, `/`에 있는 파일 시스템, 네트워크(`wasm32-wasip2`에서), 그리고 현재 디렉터리입니다. 그래서 상대 경로가 네이티브와 같이 동작합니다. 다른 런타임은 `NABI_RUNNER`로 지정합니다([16장](16-tools.html#다른-타깃)).

직접 실행하면 모듈은 런타임이 허락한 것만 받습니다. `--dir`이 없으면 모든 파일이 `NotFound`이고, `-S inherit-network`가 없으면 소켓을 바인드하거나 연결할 수 없습니다.

```text
$ wasmtime run target/wasm32-wasip2/release/hello.wasm
Hello, world!
$ wasmtime run --dir . --env LANG=C -S inherit-network -S allow-ip-name-lookup app.wasm notes.txt
```

- `--dir .`은 현재 디렉터리를 허락하고, 상대 경로는 그 안에서 열립니다. `--dir data::/data`는 `data`를 `/data`로 허락합니다.
- `--env NAME=value`는 변수 하나를 설정하고, `-S inherit-env`는 모두 넘깁니다.
- `-S inherit-network`는 소켓을, `-S allow-ip-name-lookup`은 이름 조회를 허락합니다.
- 프로그램의 인자는 모듈 뒤에 씁니다.

컴포넌트와 preview 1 모듈 모두 프로그램의 종료 코드를 그대로 넘깁니다. `exit-with-code`(`wasi:cli/exit`의 일부)가 없는 호스트는 컴포넌트에서 성공인지 실패인지만 받습니다. 0이 아닌 코드는 모두 1로 갑니다.

### 스레드

`wasm32-wasip1-threads` 모듈은 wasi-threads 제안으로 공유 메모리 위에서 스레드를 시작합니다. wasmtime은 스레드를 켜야 이 모듈을 실행합니다.

```text
$ nabi build --release --target wasm32-wasip1-threads
$ wasmtime run -W threads=y,shared-memory=y -S threads=y target/wasm32-wasip1-threads/release/hello.wasm
Hello, world!
```

wasmtime은 버전 46 이후 wasi-threads를 제거했고, 46은 `-S threads`가 사라진다고 경고합니다. 더 새 wasmtime을 쓴다면 아직 이 모듈을 실행하는 WAMR의 `iwasm`이나 `wasmer`를 `NABI_RUNNER`로 씁니다.

## 브라우저에서

`wasm32-unknown-unknown` 모듈은 호스트에 WASI preview 1 함수 몇 개를 요청하고, toolchain의 JavaScript 호스트인 `nabi.mjs`가 그것을 제공합니다. 출력은 콘솔로, 시계는 `Date.now`와 `performance.now`로, 난수는 `crypto.getRandomValues`로 갑니다. 그 밖의 호출은 모두 실패하므로 파일, 소켓, 프로세스는 `Unsupported`를 던집니다.

`nabi run --target wasm32-unknown-unknown`은 `PATH`에 있는 `node`로 모듈을 실행합니다. `nabi.mjs`는 toolchain 안, `~/.nabi/toolchains/<version>-<host>/` 아래의 `lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs`에 있습니다. `.wasm` 파일 옆에 복사해 둡니다. Node.js로 직접 실행할 수도 있습니다.

```text
$ cp ~/.nabi/toolchains/0.1.12-aarch64-apple-darwin/lib/nabi/targets/wasm32-unknown-unknown/nabi.mjs .
$ node nabi.mjs target/wasm32-unknown-unknown/release/hello.wasm
Hello, world!
```

이 모듈은 reactor입니다. `main`이 프로그램을 실행하고, 그 뒤에도 모듈이 올라와 있으므로 JavaScript가 모듈이 내보낸 함수를 부를 수 있습니다. 함수는 `#[export_name("..")] pub extern "C" fn`으로 내보냅니다.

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

`nabi build --release --target wasm32-unknown-unknown`으로 빌드하고, `calc.wasm`과 `nabi.mjs`를 페이지 옆에 두고 불러옵니다.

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

페이지에는 `calc is ready`, `add(2, 3) = 5`, `mean(10) = 4.5`가 나옵니다. 페이지는 HTTP로 제공합니다(예: `python3 -m http.server`). 브라우저는 `file://` 페이지에서 모듈을 가져오지 않습니다.

`load(wasm, options)`는 모듈을 바이트, `Response`, 또는 그 promise로 받아 `{ exports, main }`을 돌려줍니다. `run(wasm, options)`은 불러온 뒤 바로 `main`을 실행하고 종료 코드를 돌려줍니다. 옵션은 다음과 같습니다.

- `args`: 프로그램의 인자. 기본값은 `["main"]`.
- `env`: 환경 변수를 담은 객체. 기본값은 비어 있음.
- `write(fd, bytes)`: stdout(1)과 stderr(2)를 보낼 곳. 기본값은 콘솔이며 한 줄씩 씀.
- `stdin`: 프로그램이 읽을 바이트나 텍스트. 기본값에서 stdin은 끝에 있음.

내보낸 함수는 숫자를 받고 돌려줍니다. 64비트 정수는 `BigInt`입니다. 문자열과 리스트는 모듈의 메모리(`app.exports.memory`)를 거쳐 오갑니다.

`main`은 끝까지 실행된 뒤에야 페이지가 다시 그려지므로, 오래 걸리는 프로그램은 페이지를 멈추게 합니다. 그럴 때는 Web Worker에서 실행합니다. 브라우저의 메인 스레드는 블록할 수 없어서, 거기서는 `thread::sleep`과 다른 대기가 시간이 다 될 때까지 바쁘게 돕니다. Node.js와 cross-origin isolated 페이지의 Worker에서는 `Atomics.wait`로 블록합니다.

### 패키지의 JavaScript

패키지는 그 Nabi 코드가 부르는 JavaScript를 함께 가져올 수 있습니다. 모듈은 패키지의 `nabi.nabion`에 적습니다.

```nabion
Package {
    name: "canvas",
    version: "0.1.0",
    js: { modules: ["js/canvas.mjs"] },
}
```

파일 이름이 import 모듈입니다. `js/canvas.mjs`는 `#[link(wasm_import_module = "canvas")]` 블록의 함수를 제공합니다. Nabi에서 이 함수들은 숫자를 받고 돌려주는 `extern "C"` 함수입니다.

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

모듈의 default export는 프로그램의 컨텍스트를 받아 함수들을 돌려줍니다. JS 객체는 핸들, 곧 `Handles` 테이블의 `u32`로 Nabi에 넘어갑니다. 문자열이나 구조체는 모듈의 메모리를 가리키는 포인터로 넘어가고, 컨텍스트가 그것을 읽습니다.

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

이 패키지에 의존하는 프로그램을 `wasm32-unknown-unknown`용으로 빌드하면, `nabi build`가 모듈을 `.wasm` 파일 옆의 `js/canvas.mjs`로 복사하고, 모든 패키지의 모듈을 import하는 `app.glue.mjs`를 그곳에 씁니다. `nabi run`과 `node nabi.mjs app.wasm`은 이 파일을 알아서 불러옵니다. 페이지는 이 파일을 `run`이나 `load`에 넘깁니다.

```text
<script type="module">
  import { run } from "./nabi.mjs";
  import glue from "./app.glue.mjs";
  await run(fetch("app.wasm"), { glue });
</script>
```

프로그램을 다시 부르려면 JavaScript가 프로그램이 내보낸 함수 하나를 부릅니다. `nabi.exports.on_click(x, y)`는 `#[export_name("on_click")] extern "C" fn on_click(x: i32, y: i32)`를 실행합니다. `nabi publish`는 모듈이 커밋되어 있는지 검사하므로, 패키지를 쓰는 사람도 모듈을 받습니다.

## 컴포넌트와 WIT

`wasm32-wasip2` 빌드는 컴포넌트(component)입니다. 컴포넌트의 import와 export는 WIT(WebAssembly Interface Types)로 쓴 타입 있는 인터페이스입니다. 문자열, 리스트, record, variant, resource가 그대로 오가므로, Nabi로 만든 컴포넌트는 손으로 쓴 접착 코드 없이 Rust, Go, Python, JavaScript로 만든 컴포넌트를 부르거나 그 컴포넌트에 기능을 제공할 수 있습니다.

`ffi::wit::export`는 `.wit` 파일을 읽고, `#[wit::export]`는 그것을 구현하는 함수에 붙입니다. 여기서는 `src/greeter.wit`가 world를 선언합니다.

```text
package example:greeter;

world greeter {
    export greet: func(who: string) -> string;
    export add: func(a: s32, b: s32) -> s32;
}
```

그리고 `src/main.nabi`가 그것을 구현합니다.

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

경로는 소스 파일을 기준으로 합니다. WIT 이름은 Nabi 이름이 됩니다. 타입은 PascalCase, 함수와 필드는 snake_case입니다. WIT를 내보내면서 `main`도 최상위 문장도 없는 패키지는 reactor, 곧 시작할 `wasi:cli/run`이 없는 export 모음입니다. `main`이 있으면 export도 하는 프로그램입니다. wasmtime은 `--invoke`로 export를 부릅니다.

```text
$ nabi build --release --target wasm32-wasip2
$ wasmtime run --invoke 'greet("you")' target/wasm32-wasip2/release/greeter.wasm
"hello, you"
$ wasmtime run --invoke 'add(2, 3)' target/wasm32-wasip2/release/greeter.wasm
5
```

`ffi::wit::import`는 반대 방향입니다. world가 import하는 인터페이스를 부를 수 있는 Nabi 모듈로 만듭니다. 패키지 디렉터리에는 world를, 그 `deps/`에는 world가 쓰는 패키지를 둡니다. 이 예제는 모든 WASI 런타임이 제공하는 WASI 난수를 import합니다. `src/wit/dice.wit`는 다음과 같습니다.

```text
package example:dice;

world dice {
    import wasi:random/random@0.2.0;
}
```

`src/wit/deps/random.wit`에는 WASI 인터페이스 중 프로그램이 부르는 부분을 둡니다.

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

바인딩은 `ns::pkg::iface` 아래에 들어갑니다. 여기서는 `wasi::random::random`입니다. 런타임이 제공하지 않는 인터페이스는 다른 컴포넌트에서 오며, `wac plug` 같은 합성 도구로 이 컴포넌트와 이어 붙입니다.

WIT에서 `option<T>`는 `T?`, `result<T, E>`는 `throws (E)`인 함수, `list<T>`는 `List<T>`, `string`은 `str`, `record`는 구조체, `variant`와 `enum`은 열거형, resource는 `using`이나 `Drop`이 놓아 주는 핸들입니다. `async func`는 `async fn`입니다. 전체 대응은 사양의 [WIT 장](../spec/refs-standard-libraries/100-bare/108-wit.html)에 있습니다. WIT에는 컴포넌트가 필요하므로, 다른 타깃에서는 `ffi::wit`가 빌드를 멈춥니다.

```text
$ nabi build
error[E0128]: `ffi::wit` builds a WebAssembly component: it needs `--target wasm32-wasip2` (or another component target), not aarch64-apple-darwin
```

## 타깃마다 빠지는 것

파일, 소켓, 스레드, 프로세스를 쓰는 프로그램도 모든 타깃에서 빌드됩니다. 타깃이 할 수 없는 일은 실행 중에 `Unsupported`로 실패하므로, 프로그램은 그것을 확인하고 계속할 수 있습니다.

|           | `wasm32-wasip2`                        | `wasm32-wasip1-threads`                              | 브라우저                            |
| --------- | -------------------------------------- | ---------------------------------------------------- | ----------------------------------- |
| 파일      | 런타임이 허락한 것                     | 런타임이 허락한 것                                   | 없음                                |
| 소켓      | 있음(`std::net`), 런타임이 허락할 때   | 호스트가 넘긴 listener만(`TcpListener::inherited()`) | 없음. JavaScript에서 `fetch`를 부름 |
| 스레드    | 하나                                   | 있음                                                 | 하나                                |
| 프로세스  | 없음                                   | 없음                                                 | 없음                                |
| 환경 변수 | 런타임이 넘긴 것                       | 런타임이 넘긴 것                                     | `env`로 준 것                       |
| 시간대    | 허락받았을 때 호스트의 tz 데이터베이스 | 허락받았을 때 호스트의 tz 데이터베이스               | UTC와 고정 오프셋                   |

스레드가 하나인 타깃에서 `thread::spawn`은 panic을 일으키고 `thread::Builder::spawn`은 `Unsupported`를 던집니다. `par::map`과 async 태스크는 그 스레드 하나에서 그대로 동작합니다. wasm에서는 어디서나 `Command`가 `Unsupported`를 던지고, 실행 중에 코드를 불러오는 것도 없습니다. 플러그인과 핫 리로드는 네이티브 타깃용입니다. wasm용으로 다른 코드를 빌드하려면 `target_family = "wasm"`을, WASI와 브라우저를 나누려면 `target_os = "wasi"`와 `target_os = "unknown"`을 검사합니다([17장](17-conditional-compilation.html)).

## 요약

- `--target wasm32-wasip2`는 컴포넌트를, `wasm32-wasip1-threads`는 스레드가 있는 모듈을, `wasm32-unknown-unknown`은 브라우저용 모듈을 빌드합니다.
- `nabi run`, `nabi test`, `nabi bench`는 wasmtime이나 node로 실행합니다. 직접 실행할 때는 `--dir`로 파일을, `-S inherit-network`로 네트워크를 허락합니다.
- 브라우저에서는 `nabi.mjs`가 모듈을 불러옵니다. `main`이 프로그램을 실행하고, 내보낸 `extern "C"` 함수는 그 뒤에도 부를 수 있습니다.
- 패키지는 `wasm_import_module` extern이 쓸 JavaScript를 `js: { modules }`에 담아 함께 제공합니다. 빌드는 그것을 `<name>.glue.mjs`와 함께 모듈 옆에 둡니다.
- `ffi::wit::export`와 `ffi::wit::import`는 WIT 파일을 읽어 타입 있는 컴포넌트 인터페이스를 만듭니다.
- 일부 타깃에는 파일, 소켓, 스레드, 프로세스가 없습니다. 그런 호출은 `Unsupported`를 던집니다.

## 더 읽을거리

- 사양: [플랫폼 타깃](../spec/refs-lang/000-meta/006-platform-targets.html#webassembly), [타깃 가용성](../spec/refs-standard-libraries/300-std/index.html#타깃-가용성), [WIT](../spec/refs-standard-libraries/100-bare/108-wit.html), [패키지의 JS 접착 코드](../spec/refs-standard-libraries/300-std/317-js.html#패키지의-js-접착-코드)
- 러너와 다른 타깃: [16. 도구](16-tools.html#다른-타깃)
- C 호출과 함수 내보내기: [14. FFI 기초](14-ffi.html)
- 다음 장: [30. Android](30-android.html)
