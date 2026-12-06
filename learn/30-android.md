# 30. Android

Nabi builds programs and shared libraries for Android 10 and later. `x86_64-linux-android` builds for the Android emulator (an x86_64 system image). Builds for arm64 phones and tablets (`aarch64-linux-android`) are in progress: that target is tested under emulation but not on a device yet, and comes in a later release. An app's screens are Java or Kotlin, so the Nabi part is a shared library the app loads, and Java or Kotlin calls it through JNI. Command-line programs also run on the emulator, through `adb`, which is how Nabi's own tests run there.

This chapter sets up the NDK, runs a program and its tests on the emulator, builds a library for an app, and lists what differs from Linux.

## Setting up

The link needs the Android NDK, which is not part of the toolchain. Install it from Android Studio's SDK Manager (SDK Tools, NDK (Side by side)) or unpack it from the [NDK downloads page](https://developer.android.com/ndk/downloads). `nabi` looks for it in this order:

1. `ANDROID_NDK_HOME`, then `ANDROID_NDK_ROOT`.
2. The newest `ndk/<version>` of the Android SDK: `ANDROID_HOME`, then `ANDROID_SDK_ROOT`, then Android Studio's place for it (`~/Android/Sdk` on Linux, `~/Library/Android/sdk` on macOS, `%LOCALAPPDATA%\Android\Sdk` on Windows).

A link reads only the NDK's C runtime objects and the stubs of Android's C library (bionic), which are the same in every host's NDK. Without an NDK, the build stops and says what to do:

```text
$ nabi build --target x86_64-linux-android
nabi: error: no Android NDK found (looked in /home/me/Android/Sdk/ndk): set ANDROID_NDK_HOME to the NDK's directory (Android Studio: SDK Manager, SDK Tools, NDK (Side by side); or unpack it from https://developer.android.com/ndk/downloads)
```

To run what you build, you also need `adb` (SDK Manager, SDK Tools, Android SDK Platform-Tools) and an emulator with an x86_64 system image of Android 10 (API level 29) or later, made in Android Studio's Device Manager. x86_64 system images need an x86-64 computer: on an Apple silicon Mac, the emulator runs arm64 images only, so build there and run on an x86-64 machine until device builds come.

## A program on the emulator

A package with `src/main.nabi` builds into a program for Android's shell:

```text
$ nabi build --release --target x86_64-linux-android
$ adb push target/x86_64-linux-android/release/hello /data/local/tmp/
$ adb shell /data/local/tmp/hello
Hello, world!
```

`/data/local/tmp` is where the shell may write and run programs. `nabi run` does not copy the program by itself; it says how:

```text
$ nabi run --target x86_64-linux-android
nabi: error: cannot run a x86_64-linux-android executable on x86_64-unknown-linux-gnu: copy it to a device or emulator and run it there (`adb push <program> /data/local/tmp/` then `adb shell /data/local/tmp/<program>`), or set NABI_RUNNER to a program that runs it
```

A short script does both, and `NABI_RUNNER` makes it the runner of `nabi run`, `nabi test` and `nabi bench`. Save it as `adb-run.sh` and make it executable:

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

`adb shell` passes the program's exit code on. The device's shell reads the arguments again, so an argument with spaces needs quotes of its own. With several devices connected, `ANDROID_SERIAL` names the one `adb` uses.

Programs run on Android 10 (API level 29) and later, the first whose loader runs the thread-local storage the runtime keeps each thread's state in. `ANDROID_PLATFORM=34` builds for a later level; a level below 29, or one the NDK lacks, is an error that names the levels to use:

```text
$ ANDROID_PLATFORM=28 nabi build --target x86_64-linux-android
nabi: error: Android API level 28 is below Nabi's lowest, 29 (Android 10, the first with ELF TLS): write ANDROID_PLATFORM=29 or higher
```

## A library for an app

Java and Kotlin call native code through JNI, which finds a function by its name: `Java_`, the class's full name with `_` for `.`, then the method. The first two parameters are JNI's environment and the class or object; the rest are the method's. Put the functions in `src/lib.nabi`:

```nabi
use bare::ptr::CPtr;

#[export_name("Java_com_example_app_Native_add")]
pub extern "C" fn add(_env: CPtr<c_void>, _class: CPtr<c_void>, a: i32, b: i32) -> i32 {
    a + b
}
```

and ask for a shared library in `nabi.nabion`:

```nabion
Package {
    name: "calc",
    version: "0.1.0",
    lib: { kind: "cdylib" },
}
```

`nabi build --release --target x86_64-linux-android` (or `--crate-type=cdylib` without the manifest field) writes `target/x86_64-linux-android/release/libcalc.so`: the package, the standard library it uses and the runtime, in one library. Copy it into the app under `app/src/main/jniLibs/x86_64/` (`arm64-v8a/` once device builds come); the Android build packs it into the APK. Then, in Kotlin:

```text
package com.example.app

object Native {
    init { System.loadLibrary("calc") }
    external fun add(a: Int, b: Int): Int
}

val sum = Native.add(2, 3)
```

The Nabi runtime starts on the first call; nothing needs to set it up first. Calls work from any thread, but Android wants the main thread free for the screen, so keep long Nabi work off it. Values that cross are C values: numbers and pointers. Java strings and arrays are objects, read and made through the JNI functions that the environment pointer leads to; numbers and buffers are the simplest to pass ([chapter 14](14-ffi.html)).

The library loads on devices with 4 KB or 16 KB pages, as Google Play asks of apps for Android 15 and later.

## What differs from Linux

The kernel is Linux, so most Linux programs run as they are, and `std::os::linux` is there on Android too. `target_os` is `"android"`, not `"linux"`: code for both tests `any(target_os = "linux", target_os = "android")` ([chapter 17](17-conditional-compilation.html)). The rest of this section is what an Android program meets.

**Time zones.** Android has no `/etc/localtime` and no tz database in files of its own; it keeps the zones packed in one file. So `TimeZone::local()` is UTC unless `TZ` holds a POSIX rule, and `TimeZone::get` throws. This program, `zones`:

```nabi build
use std::time::TimeZone;

println(f"local zone: {TimeZone::local().name()}");
try TimeZone::get("Asia/Seoul") catch e {
    println(f"{e}");
};
```

prints on Android:

```text
$ adb shell /data/local/tmp/zones
local zone: UTC
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
$ adb shell TZ=KST-9 /data/local/tmp/zones
local zone: KST-9
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
```

An app knows its zone in Kotlin (`java.util.TimeZone.getDefault()`): pass its offset to Nabi, or ship the zone's TZif file and load it with `TimeZone::from_tzif`.

**Directories.** An app may write only in its own directories, such as `filesDir` and `cacheDir`. Its process may have no `TMPDIR`, and then `env::temp_dir()` is `/tmp`, which Android does not have: set `TMPDIR` to the app's cache directory first (`android.system.Os.setenv("TMPDIR", cacheDir.path, true)` in Kotlin). Under `adb shell`, `TMPDIR` is `/data/local/tmp` and `HOME` is `/`.

**Processes.** `Command` works. An app runs under a filter that kills it for system calls Android does not allow, so the runtime makes none that bionic does not: `ChildExt::pidfd` throws (`ENOSYS`), and `Metadata::created` throws `Unsupported`. Before Android 14 (API level 34), a `Command` with `current_dir` forks and runs the program in that directory itself, as bionic's `posix_spawn` cannot.

**Network.** `std::net` and TLS work; the system's trusted roots come from `/apex/com.android.conscrypt/cacerts` (Android 14 and later) or `/system/etc/security/cacerts`. An app needs the `INTERNET` permission in its manifest for any socket.

**Devices.** A build for `aarch64-linux-android` stops and names the target to use now:

```text
$ nabi build --target aarch64-linux-android
nabi: error: target `aarch64-linux-android` (64-bit ARM Android devices) is in progress: it is not tested on real hardware yet and comes in a later release; for now build for the emulator with `--target x86_64-linux-android`
```

## Summary

- Install the NDK; `nabi` finds it in the Android SDK, or set `ANDROID_NDK_HOME`.
- `--target x86_64-linux-android` builds for the emulator; `aarch64-linux-android`, for devices, is in progress.
- `adb push` and `adb shell` run a program; a runner script in `NABI_RUNNER` lets `nabi run` and `nabi test` do it.
- An app's code is a `cdylib` with JNI names, under `jniLibs/<abi>/`, loaded with `System.loadLibrary`.
- No tz database and no `/tmp`: bring the zone from Kotlin and set `TMPDIR`.

## Further reading

- Spec: [Platform targets](../spec/refs-lang/000-meta/006-platform-targets.html#android)
- Runners and other targets: [16. Tools](16-tools.html#other-targets)
- Libraries for other languages: [14. FFI Basics](14-ffi.html)
- The other mobile platform: [28. iOS](28-ios.html)
