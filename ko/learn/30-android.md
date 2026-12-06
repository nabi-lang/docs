# 30. Android

Nabi는 Android 10 이상용 프로그램과 공유 라이브러리를 빌드합니다. `x86_64-linux-android`는 Android 에뮬레이터(x86_64 시스템 이미지)용으로 빌드합니다. arm64 휴대폰과 태블릿용 빌드(`aarch64-linux-android`)는 진행 중입니다. 이 타깃은 에뮬레이션으로 테스트했지만 아직 기기에서는 테스트하지 않았고 이후 릴리스에서 나옵니다. 앱의 화면은 Java나 Kotlin으로 만들므로, Nabi 부분은 앱이 불러오는 공유 라이브러리가 되고 Java나 Kotlin은 JNI로 그것을 부릅니다. 명령줄 프로그램도 `adb`를 거쳐 에뮬레이터에서 돌며, Nabi 자체 테스트도 거기서 그렇게 돕니다.

이 장에서는 NDK를 준비하고, 에뮬레이터에서 프로그램과 테스트를 실행하고, 앱용 라이브러리를 빌드하고, Linux와 다른 점을 정리합니다.

## 준비

링크에는 Android NDK가 필요하며, NDK는 toolchain에 들어 있지 않습니다. Android Studio의 SDK Manager(SDK Tools, NDK (Side by side))에서 설치하거나 [NDK 다운로드 페이지](https://developer.android.com/ndk/downloads)에서 받아 풉니다. `nabi`는 다음 순서로 NDK를 찾습니다.

1. `ANDROID_NDK_HOME`, 그다음 `ANDROID_NDK_ROOT`.
2. Android SDK의 가장 새로운 `ndk/<version>`. SDK는 `ANDROID_HOME`, 그다음 `ANDROID_SDK_ROOT`, 그다음 Android Studio가 SDK를 두는 곳(Linux는 `~/Android/Sdk`, macOS는 `~/Library/Android/sdk`, Windows는 `%LOCALAPPDATA%\Android\Sdk`)입니다.

링크는 NDK의 C 런타임 객체와 Android C 라이브러리(bionic)의 스텁만 읽고, 이것은 어느 호스트용 NDK에서나 같습니다. NDK가 없으면 빌드는 멈추고 무엇을 할지 알려 줍니다.

```text
$ nabi build --target x86_64-linux-android
nabi: error: no Android NDK found (looked in /home/me/Android/Sdk/ndk): set ANDROID_NDK_HOME to the NDK's directory (Android Studio: SDK Manager, SDK Tools, NDK (Side by side); or unpack it from https://developer.android.com/ndk/downloads)
```

빌드한 것을 실행하려면 `adb`(SDK Manager, SDK Tools, Android SDK Platform-Tools)와, Android Studio의 Device Manager에서 만든 Android 10(API 레벨 29) 이상의 x86_64 시스템 이미지 에뮬레이터도 필요합니다. x86_64 시스템 이미지는 x86-64 컴퓨터에서만 돕니다. Apple silicon Mac의 에뮬레이터는 arm64 이미지만 실행하므로, 기기용 빌드가 나오기 전까지는 Mac에서 빌드하고 x86-64 기계에서 실행합니다.

## 에뮬레이터에서 프로그램 실행

`src/main.nabi`가 있는 패키지는 Android 셸에서 도는 프로그램으로 빌드됩니다.

```text
$ nabi build --release --target x86_64-linux-android
$ adb push target/x86_64-linux-android/release/hello /data/local/tmp/
$ adb shell /data/local/tmp/hello
Hello, world!
```

`/data/local/tmp`는 셸이 쓰고 실행할 수 있는 곳입니다. `nabi run`은 프로그램을 스스로 복사하지 않고 방법을 알려 줍니다.

```text
$ nabi run --target x86_64-linux-android
nabi: error: cannot run a x86_64-linux-android executable on x86_64-unknown-linux-gnu: copy it to a device or emulator and run it there (`adb push <program> /data/local/tmp/` then `adb shell /data/local/tmp/<program>`), or set NABI_RUNNER to a program that runs it
```

짧은 스크립트가 두 단계를 모두 하고, `NABI_RUNNER`는 그 스크립트를 `nabi run`, `nabi test`, `nabi bench`의 러너로 만듭니다. `adb-run.sh`로 저장하고 실행 권한을 줍니다.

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

`adb shell`은 프로그램의 종료 코드를 그대로 넘깁니다. 기기의 셸이 인자를 한 번 더 읽으므로, 공백이 든 인자에는 따옴표가 따로 필요합니다. 기기가 여러 대 연결되어 있으면 `ANDROID_SERIAL`로 `adb`가 쓸 기기를 지정합니다.

프로그램은 Android 10(API 레벨 29) 이상에서 돕니다. 런타임은 스레드마다의 상태를 스레드 로컬 저장소에 두는데, 로더가 그것을 처음 지원하는 버전이 Android 10입니다. `ANDROID_PLATFORM=34`는 더 높은 레벨용으로 빌드합니다. 29보다 낮은 레벨이나 NDK에 없는 레벨은 에러가 되고, 에러는 쓸 수 있는 레벨을 알려 줍니다.

```text
$ ANDROID_PLATFORM=28 nabi build --target x86_64-linux-android
nabi: error: Android API level 28 is below Nabi's lowest, 29 (Android 10, the first with ELF TLS): write ANDROID_PLATFORM=29 or higher
```

## 앱을 위한 라이브러리

Java와 Kotlin은 JNI로 네이티브 코드를 부르고, JNI는 함수를 이름으로 찾습니다. 이름은 `Java_`, `.`을 `_`로 바꾼 클래스의 전체 이름, 그리고 메서드 이름입니다. 앞의 두 매개변수는 JNI 환경과 클래스나 객체이고, 나머지가 메서드의 매개변수입니다. 함수를 `src/lib.nabi`에 둡니다.

```nabi
use bare::ptr::CPtr;

#[export_name("Java_com_example_app_Native_add")]
pub extern "C" fn add(_env: CPtr<c_void>, _class: CPtr<c_void>, a: i32, b: i32) -> i32 {
    a + b
}
```

그리고 `nabi.nabion`에서 공유 라이브러리를 요청합니다.

```nabion
Package {
    name: "calc",
    version: "0.1.0",
    lib: { kind: "cdylib" },
}
```

`nabi build --release --target x86_64-linux-android`(매니페스트 필드 없이는 `--crate-type=cdylib`)는 `target/x86_64-linux-android/release/libcalc.so`를 씁니다. 패키지, 패키지가 쓰는 표준 라이브러리, 런타임을 담은 라이브러리 하나입니다. 앱의 `app/src/main/jniLibs/x86_64/`(기기용 빌드가 나오면 `arm64-v8a/`) 아래에 복사하면 Android 빌드가 APK에 넣습니다. 그다음 Kotlin에서 이렇게 씁니다.

```text
package com.example.app

object Native {
    init { System.loadLibrary("calc") }
    external fun add(a: Int, b: Int): Int
}

val sum = Native.add(2, 3)
```

Nabi 런타임은 첫 호출에서 시작하므로 먼저 설정할 것은 없습니다. 어느 스레드에서 불러도 되지만 Android는 화면을 위해 메인 스레드가 비어 있기를 바라므로, 오래 걸리는 Nabi 작업은 메인 스레드 밖에서 돌리세요. 경계를 넘는 값은 C 값입니다. 숫자와 포인터입니다. Java의 문자열과 배열은 객체이므로 환경 포인터가 가리키는 JNI 함수로 읽고 만듭니다. 숫자와 버퍼가 가장 넘기기 쉽습니다([14장](14-ffi.html)).

라이브러리는 페이지가 4 KB인 기기에서도 16 KB인 기기에서도 로드됩니다. Google Play가 Android 15 이상용 앱에 요구하는 것입니다.

## Linux와 다른 점

커널이 Linux이므로 Linux 프로그램은 대부분 그대로 돌고, Android에도 `std::os::linux`가 있습니다. `target_os`는 `"linux"`가 아니라 `"android"`입니다. 둘 다를 위한 코드는 `any(target_os = "linux", target_os = "android")`를 검사합니다([17장](17-conditional-compilation.html)). 이 절의 나머지는 Android 프로그램이 만나는 것들입니다.

**시간대.** Android에는 `/etc/localtime`이 없고, 파일로 된 tz 데이터베이스도 없습니다. 시간대를 파일 하나에 묶어 둡니다. 그래서 `TZ`에 POSIX 규칙이 없으면 `TimeZone::local()`은 UTC이고, `TimeZone::get`은 에러를 던집니다. 다음 프로그램 `zones`는

```nabi build
use std::time::TimeZone;

println(f"local zone: {TimeZone::local().name()}");
try TimeZone::get("Asia/Seoul") catch e {
    println(f"{e}");
};
```

Android에서 이렇게 출력합니다.

```text
$ adb shell /data/local/tmp/zones
local zone: UTC
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
$ adb shell TZ=KST-9 /data/local/tmp/zones
local zone: KST-9
unknown time zone `Asia/Seoul`: this system has no tz database in /usr/share/zoneinfo, /usr/lib/zoneinfo, /usr/share/lib/zoneinfo, /etc/zoneinfo; without one only `UTC` and offsets such as `+09:00` work (set TZDIR to a tz database)
```

앱은 Kotlin에서 자기 시간대를 압니다(`java.util.TimeZone.getDefault()`). 그 오프셋을 Nabi에 넘기거나, 그 시간대의 TZif 파일을 앱에 담아 `TimeZone::from_tzif`로 읽습니다.

**디렉터리.** 앱은 `filesDir`, `cacheDir` 같은 자기 디렉터리에만 쓸 수 있습니다. 앱의 프로세스에는 `TMPDIR`이 없을 수 있고, 그러면 `env::temp_dir()`은 Android에 없는 `/tmp`가 됩니다. 먼저 `TMPDIR`을 앱의 캐시 디렉터리로 설정하세요(Kotlin에서 `android.system.Os.setenv("TMPDIR", cacheDir.path, true)`). `adb shell` 아래에서는 `TMPDIR`이 `/data/local/tmp`이고 `HOME`은 `/`입니다.

**프로세스.** `Command`는 동작합니다. 앱은 Android가 허락하지 않는 시스템 호출을 하면 종료시키는 필터 아래에서 돌므로, 런타임은 bionic이 하지 않는 시스템 호출을 하지 않습니다. `ChildExt::pidfd`는 에러(`ENOSYS`)를 던지고, `Metadata::created`는 `Unsupported`를 던집니다. Android 14(API 레벨 34) 전에는 bionic의 `posix_spawn`이 자식의 디렉터리를 바꾸지 못하므로, `current_dir`가 있는 `Command`는 fork한 뒤 그 디렉터리에서 프로그램을 직접 실행합니다.

**네트워크.** `std::net`과 TLS는 동작합니다. 시스템이 신뢰하는 루트 인증서는 `/apex/com.android.conscrypt/cacerts`(Android 14 이상)나 `/system/etc/security/cacerts`에서 옵니다. 앱이 소켓을 쓰려면 매니페스트에 `INTERNET` 권한이 있어야 합니다.

**기기.** `aarch64-linux-android`용 빌드는 멈추고 지금 쓸 타깃을 알려 줍니다.

```text
$ nabi build --target aarch64-linux-android
nabi: error: target `aarch64-linux-android` (64-bit ARM Android devices) is in progress: it is not tested on real hardware yet and comes in a later release; for now build for the emulator with `--target x86_64-linux-android`
```

## 요약

- NDK를 설치합니다. `nabi`는 Android SDK에서 NDK를 찾고, 다른 곳에 있으면 `ANDROID_NDK_HOME`을 설정합니다.
- `--target x86_64-linux-android`는 에뮬레이터용으로 빌드합니다. 기기용인 `aarch64-linux-android`는 진행 중입니다.
- `adb push`와 `adb shell`로 프로그램을 실행합니다. `NABI_RUNNER`에 러너 스크립트를 주면 `nabi run`과 `nabi test`가 그렇게 합니다.
- 앱의 코드는 JNI 이름을 쓰는 `cdylib`이며, `jniLibs/<abi>/` 아래에 두고 `System.loadLibrary`로 불러옵니다.
- tz 데이터베이스와 `/tmp`가 없습니다. 시간대는 Kotlin에서 가져오고 `TMPDIR`을 설정합니다.

## 더 읽을거리

- 사양: [플랫폼 타깃](../spec/refs-lang/000-meta/006-platform-targets.html#android)
- 러너와 다른 타깃: [16. 도구](16-tools.html#다른-타깃)
- 다른 언어를 위한 라이브러리: [14. FFI 기초](14-ffi.html)
- 다른 모바일 플랫폼: [28. iOS](28-ios.html)
