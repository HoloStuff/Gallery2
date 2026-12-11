# Gallery2 (KitKat) — Standalone Gradle Build

Standalone Gradle + NDK + RenderScript build for AOSP KitKat **Gallery2** (`com.android.gallery3d.kitkat`), including native `libjni_eglfence`, `libjni_filtershow_filters`, and RenderScript FilterShow shaders, buildable from the command line without Android Studio.

## Prerequisites

- **JDK 17** (`java` / `javac` in `PATH` or `JAVA_HOME` set)
- **Android SDK** with:
  - `platforms;android-25`
  - `build-tools;35.0.0` (includes `llvm-rs-cc` and `renderscript-v8.jar`)
  - `ndk;30.0.16248370` (or update `ndkVersion` in `build.gradle` to your installed NDK)
- **Internet access** on the first build for Gradle dependencies (`support-v13`, `xmpcore`, `isoparser`)

## SDK Configuration

Set your SDK path in `local.properties` (gitignored):
```properties
sdk.dir=/media/pc/data/android-sdk
```
Or export `ANDROID_HOME=/media/pc/data/android-sdk`.

## Building

```bash
./gradlew assembleDebug
```
Output APK: `build/outputs/apk/debug/Gallery2-debug.apk`

For a release build:
```bash
./gradlew assembleRelease
```

## Installing & Testing via ADB

```bash
adb -s emulator-5554 install -r build/outputs/apk/debug/Gallery2-debug.apk
adb -s emulator-5554 shell am start -n com.android.gallery3d.kitkat/com.android.gallery3d.app.GalleryActivity
```

## Notes

- Uses `applicationId 'com.android.gallery3d.kitkat'` and `${applicationId}` / `BuildConfig.APPLICATION_ID` for permissions and content providers (`GalleryProvider`, `PhotoProvider`, `SharedImageProvider`) so it installs side-by-side with the system Gallery app.
- Compiles the 5 `.rs` RenderScript filters via a custom `compileGalleryRenderScript` task (including an automatic `libncurses.so.5` -> `libncurses.so.6` compatibility symlink on modern Linux distros where `libncurses5` is not installed).
- Builds `jni/Android.mk` (`libjni_eglfence`, `libjni_filtershow_filters`) with NDK Clang C99/C11 fixes (`<stdlib.h>`, `extern`/`static __inline__`, `LOCAL_LDLIBS`).
- Replaced removed `android.util.FloatMath` calls with `java.lang.Math`, updated XML namespaces to `res-auto`, and enabled `org.apache.http.legacy`.

## Screenshots

<p>
  <img src="screenshots/gallery2.png" alt="Gallery2" width="260" />
</p>
