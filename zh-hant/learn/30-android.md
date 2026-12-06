# 30. Android

Nabi 為 Android 10 以上建置程式與共用函式庫。`x86_64-linux-android` 為 Android 模擬器（x86_64 系統映像檔）建置。給 arm64 手機與平板的建置（`aarch64-linux-android`）仍在進行中：該目標已在模擬環境中測試，但尚未在實體裝置上測試，會在之後的版本推出。app 的畫面以 Java 或 Kotlin 撰寫，因此 Nabi 部分是 app 載入的共用函式庫，Java 或 Kotlin 透過 JNI 呼叫它。命令列程式也可以透過 `adb` 在模擬器上執行，Nabi 自己的測試就是這樣在那裡執行的。

本章設定 NDK，在模擬器上執行程式及其測試，為 app 建置一個函式庫，並列出與 Linux 的不同之處。

## 準備工作

連結需要 Android NDK，它不包含在工具鏈中。可以從 Android Studio 的 SDK Manager（SDK Tools、NDK (Side by side)）安裝，或從 [NDK 下載頁面](https://developer.android.com/ndk/downloads)下載後解壓縮。`nabi` 依下列順序尋找它：

1. `ANDROID_NDK_HOME`，然後是 `ANDROID_NDK_ROOT`。
2. Android SDK 中最新的 `ndk/<version>`：SDK 依序是 `ANDROID_HOME`、`ANDROID_SDK_ROOT`，然後是 Android Studio 存放 SDK 的位置（Linux 上是 `~/Android/Sdk`，macOS 上是 `~/Library/Android/sdk`，Windows 上是 `%LOCALAPPDATA%\Android\Sdk`）。

連結只讀取 NDK 的 C 執行環境目的檔與 Android C 函式庫（bionic）的存根，這些在每種主機的 NDK 中都相同。沒有 NDK 時，建置會停止並說明該怎麼做：

```text
$ nabi build --target x86_64-linux-android
nabi: error: no Android NDK found (looked in /home/me/Android/Sdk/ndk): set ANDROID_NDK_HOME to the NDK's directory (Android Studio: SDK Manager, SDK Tools, NDK (Side by side); or unpack it from https://developer.android.com/ndk/downloads)
```

要執行建置出的程式，還需要 `adb`（SDK Manager、SDK Tools、Android SDK Platform-Tools），以及在 Android Studio 的 Device Manager 中建立、使用 Android 10（API level 29）以上 x86_64 系統映像檔的模擬器。x86_64 系統映像檔需要 x86-64 電腦：在 Apple silicon Mac 上，模擬器只執行 arm64 映像檔，所以在裝置建置推出之前，請在 Mac 上建置，在 x86-64 機器上執行。

## 在模擬器上執行程式

含有 `src/main.nabi` 的套件會建置成在 Android shell 中執行的程式：

```text
$ nabi build --release --target x86_64-linux-android
$ adb push target/x86_64-linux-android/release/hello /data/local/tmp/
$ adb shell /data/local/tmp/hello
Hello, world!
```

`/data/local/tmp` 是 shell 可以寫入並執行程式的位置。`nabi run` 不會自己複製程式，而是告訴你怎麼做：

```text
$ nabi run --target x86_64-linux-android
nabi: error: cannot run a x86_64-linux-android executable on x86_64-unknown-linux-gnu: copy it to a device or emulator and run it there (`adb push <program> /data/local/tmp/` then `adb shell /data/local/tmp/<program>`), or set NABI_RUNNER to a program that runs it
```

一個簡短的指令碼就能完成這兩步，`NABI_RUNNER` 讓它成為 `nabi run`、`nabi test` 和 `nabi bench` 的執行器。把它存成 `adb-run.sh` 並設為可執行：

```sh
#!/bin/sh
# Run an Android program on the device or emulator adb is connected to.
set -e
adb push "$1" /data/local/tmp/ > /dev/null 2>&1
p=/data/local/tmp/$(basename "$1")
shift
adb shell "$p" "$@"
```

```text
$ NABI_RUNNER=$PWD/adb-run.sh nabi test --target x86_64-linux-android
   Compiling mathx (.)
    Finished in 1.29s

running 1 test
test gcd_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 filtered out; finished in 0.65s
```

`adb shell` 會傳回程式的結束碼。裝置上的 shell 會再解析一次引數，所以含空格的引數需要另加引號。連接了多台裝置時，用 `ANDROID_SERIAL` 指定 `adb` 使用哪一台。

程式可在 Android 10（API level 29）以上執行：執行環境把每個執行緒的狀態放在執行緒區域儲存中，而 Android 10 是載入器最早支援它的版本。`ANDROID_PLATFORM=34` 會為較高的 level 建置；低於 29 的 level，或 NDK 中沒有的 level，都是錯誤，錯誤訊息會給出可用的 level：

```text
$ ANDROID_PLATFORM=28 nabi build --target x86_64-linux-android
nabi: error: Android API level 28 is below Nabi's lowest, 29 (Android 10, the first with ELF TLS): write ANDROID_PLATFORM=29 or higher
```

## 給 app 使用的函式庫

Java 與 Kotlin 透過 JNI 呼叫原生程式碼，JNI 依名稱尋找函式：`Java_`，加上把 `.` 換成 `_` 的類別完整名稱，再加上方法名稱。前兩個參數是 JNI 環境與類別或物件，其餘是方法的參數。把函式放在 `src/lib.nabi` 中：

```nabi
use bare::ptr::CPtr;

#[export_name("Java_com_example_app_Native_add")]
pub extern "C" fn add(_env: CPtr<c_void>, _class: CPtr<c_void>, a: i32, b: i32) -> i32 {
    a + b
}
```

並在 `nabi.nabion` 中要求建置共用函式庫：

```nabion
Package {
    name: "calc",
    version: "0.1.0",
    lib: { kind: "cdylib" },
}
```

`nabi build --release --target x86_64-linux-android`（沒有這個清單欄位時用 `--crate-type=cdylib`）寫出 `target/x86_64-linux-android/release/libcalc.so`：套件、它用到的標準函式庫與執行環境，合成一個函式庫。把它複製到 app 的 `app/src/main/jniLibs/x86_64/` 下（裝置建置推出後則是 `arm64-v8a/`），Android 建置會把它打包進 APK。然後在 Kotlin 中：

```text
package com.example.app

object Native {
    init { System.loadLibrary("calc") }
    external fun add(a: Int, b: Int): Int
}

val sum = Native.add(2, 3)
```

Nabi 執行環境在第一次呼叫時啟動，不需事先設定。可以從任何執行緒呼叫，但 Android 希望主執行緒留給畫面，所以耗時的 Nabi 工作請放在主執行緒之外。跨越邊界的值是 C 值：數字與指標。Java 的字串與陣列是物件，要透過環境指標所指向的 JNI 函式來讀取與建立；數字與緩衝區最容易傳遞（[第 14 章](14-ffi.html)）。

函式庫可以在 4 KB 或 16 KB 分頁的裝置上載入，這正是 Google Play 對 Android 15 以上 app 的要求。

## 與 Linux 的不同之處

核心是 Linux，所以 Linux 程式大多可以照原樣執行，Android 上也有 `std::os::linux`。`target_os` 是 `"android"`，不是 `"linux"`：同時面向兩者的程式碼要檢查 `any(target_os = "linux", target_os = "android")`（[第 17 章](17-conditional-compilation.html)）。本節其餘部分是 Android 程式會遇到的情況。

**時區。** Android 沒有 `/etc/localtime`，也沒有以檔案形式存放的 tz 資料庫，它把所有時區打包在一個檔案裡。所以除非 `TZ` 中是 POSIX 規則，`TimeZone::local()` 都是 UTC，而 `TimeZone::get` 會擲回錯誤。下面這個程式 `zones`：

```nabi build
use std::time::TimeZone;

println(f"local zone: {TimeZone::local().name()}");
try TimeZone::get("Asia/Seoul") catch e {
    println(f"{e}");
};
```

在 Android 上輸出：

```text
$ adb shell /data/local/tmp/zones
local zone: UTC
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
$ adb shell TZ=KST-9 /data/local/tmp/zones
local zone: KST-9
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
```

app 在 Kotlin 中知道自己的時區（`java.util.TimeZone.getDefault()`）：把它的偏移傳給 Nabi，或者在 app 中附帶該時區的 TZif 檔案，用 `TimeZone::from_tzif` 載入。

**目錄。** app 只能寫入自己的目錄，例如 `filesDir` 和 `cacheDir`。app 的行程可能沒有 `TMPDIR`，這時 `env::temp_dir()` 是 `/tmp`，而 Android 上沒有它：請先把 `TMPDIR` 設為 app 的快取目錄（在 Kotlin 中用 `android.system.Os.setenv("TMPDIR", cacheDir.path, true)`）。在 `adb shell` 下，`TMPDIR` 是 `/data/local/tmp`，`HOME` 是 `/`。

**行程。** `Command` 可以使用。app 在一個過濾器之下執行，進行 Android 不允許的系統呼叫會被終止，所以執行環境不做 bionic 不做的系統呼叫：`ChildExt::pidfd` 擲回錯誤（`ENOSYS`），`Metadata::created` 擲回 `Unsupported`。在 Android 14（API level 34）之前，bionic 的 `posix_spawn` 無法改變子行程的目錄，所以帶有 `current_dir` 的 `Command` 會先 fork，再在該目錄中執行程式。

**網路。** `std::net` 與 TLS 可以使用；系統信任的根憑證來自 `/apex/com.android.conscrypt/cacerts`（Android 14 以上）或 `/system/etc/security/cacerts`。app 要使用通訊端，清單中必須有 `INTERNET` 權限。

**裝置。** 給 `aarch64-linux-android` 的建置會停止，並給出現在應使用的目標：

```text
$ nabi build --target aarch64-linux-android
nabi: error: target `aarch64-linux-android` (64-bit ARM Android devices) is in progress: it is not tested on real hardware yet and comes in a later release; for now build for the emulator with `--target x86_64-linux-android`
```

## 小結

- 安裝 NDK；`nabi` 會在 Android SDK 中找到它，也可以設定 `ANDROID_NDK_HOME`。
- `--target x86_64-linux-android` 為模擬器建置；給裝置的 `aarch64-linux-android` 仍在進行中。
- 用 `adb push` 和 `adb shell` 執行程式；把執行器指令碼設到 `NABI_RUNNER` 中，`nabi run` 和 `nabi test` 就會這樣做。
- app 的程式碼是採用 JNI 命名的 `cdylib`，放在 `jniLibs/<abi>/` 下，以 `System.loadLibrary` 載入。
- 沒有 tz 資料庫，也沒有 `/tmp`：從 Kotlin 取得時區，並設定 `TMPDIR`。

## 延伸閱讀

- 規格：[平台目標](../spec/refs-lang/000-meta/006-platform-targets.html#android)
- 執行器與其他目標：[16. 工具](16-tools.html#其他目標)
- 給其他語言使用的函式庫：[14. FFI 基礎](14-ffi.html)
- 另一個行動平台：[28. iOS](28-ios.html)
