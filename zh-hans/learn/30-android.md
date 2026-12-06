# 30. Android

Nabi 为 Android 10 及以后的版本构建程序和共享库。`x86_64-linux-android` 为 Android 模拟器（x86_64 系统镜像）构建。面向 arm64 手机和平板的构建（`aarch64-linux-android`）仍在进行中：这个目标已在模拟环境中测试，但尚未在设备上测试，会在以后的版本中提供。应用的界面用 Java 或 Kotlin 编写，因此 Nabi 部分是应用加载的共享库，Java 或 Kotlin 通过 JNI 调用它。命令行程序也可以通过 `adb` 在模拟器上运行，Nabi 自己的测试就是这样在那里运行的。

本章配置 NDK，在模拟器上运行程序及其测试，为应用构建一个库，并列出与 Linux 的不同之处。

## 准备工作

链接需要 Android NDK，它不包含在工具链中。可以从 Android Studio 的 SDK Manager（SDK Tools、NDK (Side by side)）安装，或从 [NDK 下载页面](https://developer.android.com/ndk/downloads)下载后解压。`nabi` 按以下顺序查找它：

1. `ANDROID_NDK_HOME`，然后是 `ANDROID_NDK_ROOT`。
2. Android SDK 中最新的 `ndk/<version>`：SDK 依次是 `ANDROID_HOME`、`ANDROID_SDK_ROOT`，然后是 Android Studio 存放 SDK 的位置（Linux 上是 `~/Android/Sdk`，macOS 上是 `~/Library/Android/sdk`，Windows 上是 `%LOCALAPPDATA%\Android\Sdk`）。

链接只读取 NDK 的 C 运行时目标文件和 Android C 库（bionic）的存根，这些在每种主机的 NDK 中都相同。没有 NDK 时，构建会停止并说明该怎么做：

```text
$ nabi build --target x86_64-linux-android
nabi: error: no Android NDK found (looked in /home/me/Android/Sdk/ndk): set ANDROID_NDK_HOME to the NDK's directory (Android Studio: SDK Manager, SDK Tools, NDK (Side by side); or unpack it from https://developer.android.com/ndk/downloads)
```

要运行构建出的程序，还需要 `adb`（SDK Manager、SDK Tools、Android SDK Platform-Tools），以及在 Android Studio 的 Device Manager 中创建的、使用 Android 10（API level 29）或更高版本 x86_64 系统镜像的模拟器。x86_64 系统镜像需要 x86-64 计算机：在 Apple silicon Mac 上，模拟器只运行 arm64 镜像，所以在设备构建推出之前，请在 Mac 上构建，在 x86-64 机器上运行。

## 在模拟器上运行程序

带有 `src/main.nabi` 的包会构建成在 Android shell 中运行的程序：

```text
$ nabi build --release --target x86_64-linux-android
$ adb push target/x86_64-linux-android/release/hello /data/local/tmp/
$ adb shell /data/local/tmp/hello
Hello, world!
```

`/data/local/tmp` 是 shell 可以写入并运行程序的位置。`nabi run` 不会自己复制程序，而是告诉你怎么做：

```text
$ nabi run --target x86_64-linux-android
nabi: error: cannot run a x86_64-linux-android executable on x86_64-unknown-linux-gnu: copy it to a device or emulator and run it there (`adb push <program> /data/local/tmp/` then `adb shell /data/local/tmp/<program>`), or set NABI_RUNNER to a program that runs it
```

一个简短的脚本就能完成这两步，`NABI_RUNNER` 让它成为 `nabi run`、`nabi test` 和 `nabi bench` 的运行器。把它保存为 `adb-run.sh` 并设为可执行：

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

`adb shell` 会传回程序的退出码。设备上的 shell 会再解析一次参数，所以含空格的参数需要另加引号。连接了多台设备时，用 `ANDROID_SERIAL` 指定 `adb` 使用哪一台。

程序在 Android 10（API level 29）及以后的版本上运行：运行时把每个线程的状态放在线程局部存储中，而 Android 10 是加载器最早支持它的版本。`ANDROID_PLATFORM=34` 为更高的 level 构建；低于 29 的 level，或 NDK 中没有的 level，都是错误，错误信息会给出可用的 level：

```text
$ ANDROID_PLATFORM=28 nabi build --target x86_64-linux-android
nabi: error: Android API level 28 is below Nabi's lowest, 29 (Android 10, the first with ELF TLS): write ANDROID_PLATFORM=29 or higher
```

## 为应用构建的库

Java 和 Kotlin 通过 JNI 调用本机代码，JNI 按名称查找函数：`Java_`，加上把 `.` 换成 `_` 的类全名，再加上方法名。前两个参数是 JNI 环境和类或对象，其余是方法的参数。把函数放在 `src/lib.nabi` 中：

```nabi
use bare::ptr::CPtr;

#[export_name("Java_com_example_app_Native_add")]
pub extern "C" fn add(_env: CPtr<c_void>, _class: CPtr<c_void>, a: i32, b: i32) -> i32 {
    a + b
}
```

并在 `nabi.nabion` 中要求构建共享库：

```nabion
Package {
    name: "calc",
    version: "0.1.0",
    lib: { kind: "cdylib" },
}
```

`nabi build --release --target x86_64-linux-android`（没有这个清单字段时用 `--crate-type=cdylib`）写出 `target/x86_64-linux-android/release/libcalc.so`：包、它用到的标准库和运行时，合成一个库。把它复制到应用的 `app/src/main/jniLibs/x86_64/` 下（设备构建推出后则是 `arm64-v8a/`），Android 构建会把它打包进 APK。然后在 Kotlin 中：

```text
package com.example.app

object Native {
    init { System.loadLibrary("calc") }
    external fun add(a: Int, b: Int): Int
}

val sum = Native.add(2, 3)
```

Nabi 运行时在第一次调用时启动，无需事先设置。可以从任何线程调用，但 Android 希望主线程留给界面，所以耗时的 Nabi 工作请放在主线程之外。跨越边界的值是 C 值：数字和指针。Java 的字符串和数组是对象，要通过环境指针所指向的 JNI 函数来读取和创建；数字和缓冲区最容易传递（[第 14 章](14-ffi.html)）。

库可以在 4 KB 或 16 KB 页面的设备上加载，这正是 Google Play 对 Android 15 及以后版本的应用的要求。

## 与 Linux 的不同之处

内核就是 Linux，所以 Linux 程序大多可以原样运行，Android 上也有 `std::os::linux`。`target_os` 是 `"android"`，不是 `"linux"`：同时面向两者的代码要检查 `any(target_os = "linux", target_os = "android")`（[第 17 章](17-conditional-compilation.html)）。本节其余部分是 Android 程序会遇到的情况。

**时区。** Android 没有 `/etc/localtime`，也没有以文件形式存放的 tz 数据库，它把所有时区打包在一个文件里。所以除非 `TZ` 中是 POSIX 规则，`TimeZone::local()` 都是 UTC，而 `TimeZone::get` 会抛出错误。下面这个程序 `zones`：

```nabi build
use std::time::TimeZone;

println(f"local zone: {TimeZone::local().name()}");
try TimeZone::get("Asia/Seoul") catch e {
    println(f"{e}");
};
```

在 Android 上输出：

```text
$ adb shell /data/local/tmp/zones
local zone: UTC
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
$ adb shell TZ=KST-9 /data/local/tmp/zones
local zone: KST-9
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
```

应用在 Kotlin 中知道自己的时区（`java.util.TimeZone.getDefault()`）：把它的偏移传给 Nabi，或者在应用中附带该时区的 TZif 文件，用 `TimeZone::from_tzif` 加载。

**目录。** 应用只能写入自己的目录，如 `filesDir` 和 `cacheDir`。应用的进程可能没有 `TMPDIR`，这时 `env::temp_dir()` 是 `/tmp`，而 Android 上没有它：请先把 `TMPDIR` 设为应用的缓存目录（在 Kotlin 中用 `android.system.Os.setenv("TMPDIR", cacheDir.path, true)`）。在 `adb shell` 下，`TMPDIR` 是 `/data/local/tmp`，`HOME` 是 `/`。

**进程。** `Command` 可以使用。应用运行在一个过滤器之下，进行 Android 不允许的系统调用会被杀掉，所以运行时不做 bionic 不做的系统调用：`ChildExt::pidfd` 抛出错误（`ENOSYS`），`Metadata::created` 抛出 `Unsupported`。在 Android 14（API level 34）之前，bionic 的 `posix_spawn` 无法改变子进程的目录，所以带 `current_dir` 的 `Command` 会先 fork，再在该目录中运行程序。

**网络。** `std::net` 和 TLS 可以使用；系统信任的根证书来自 `/apex/com.android.conscrypt/cacerts`（Android 14 及以后）或 `/system/etc/security/cacerts`。应用要使用套接字，清单中必须有 `INTERNET` 权限。

**设备。** 面向 `aarch64-linux-android` 的构建会停止，并给出现在应使用的目标：

```text
$ nabi build --target aarch64-linux-android
nabi: error: target `aarch64-linux-android` (64-bit ARM Android devices) is in progress: it is not tested on real hardware yet and comes in a later release; for now build for the emulator with `--target x86_64-linux-android`
```

## 小结

- 安装 NDK；`nabi` 会在 Android SDK 中找到它，也可以设置 `ANDROID_NDK_HOME`。
- `--target x86_64-linux-android` 为模拟器构建；面向设备的 `aarch64-linux-android` 仍在进行中。
- 用 `adb push` 和 `adb shell` 运行程序；把运行器脚本设到 `NABI_RUNNER` 中，`nabi run` 和 `nabi test` 就会这样做。
- 应用的代码是使用 JNI 命名的 `cdylib`，放在 `jniLibs/<abi>/` 下，用 `System.loadLibrary` 加载。
- 没有 tz 数据库，也没有 `/tmp`：从 Kotlin 取得时区，并设置 `TMPDIR`。

## 延伸阅读

- 规范：[平台目标](../spec/refs-lang/000-meta/006-platform-targets.html#android)
- 运行器与其他目标：[16. 工具](16-tools.html#其他目标)
- 供其他语言使用的库：[14. FFI 基础](14-ffi.html)
- 另一个移动平台：[28. iOS](28-ios.html)
