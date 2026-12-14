# Build guide

Prerequisites: JDK 17, Android SDK platform `android-37.0` +
build-tools `37.0.0` (Android 17 / API 37), `adb` for device steps.

```bash
# 1. Sibling checkouts (composite builds need this exact layout)
mkdir micam-lisa && cd micam-lisa
for r in camera-ui camera-core eis-engine device-lisa-config; do
  git clone https://github.com/micam-lisa/$r.git
done

# 2. Unit tests (libraries)
(cd eis-engine && ./gradlew :eis:testDebugUnitTest)
(cd camera-core && ./gradlew :core:testDebugUnitTest)

# 3. App APK
cd camera-ui && ./gradlew :app:assembleDebug
# → app/build/outputs/apk/debug/app-debug.apk

# 4. Install + verify on a connected lisa
scripts/install.sh            # build, install, launch
scripts/capture-logcat.sh     # EIS/HAL evidence bundle
```

Notes:

- `compileSdk`/`targetSdk` are **37** (Android 17) in every module;
  `minSdk` is 29. AGP 8.13.2 + Kotlin 2.1.20 + Gradle 8.14.2.
- No device was attached during initial development: builds and JVM unit
  tests pass headless; on-device verification steps are §4 above and must
  be run before changing any status in PORTING-STATUS.md to *verified*.
- RE baseline (optional, local only):
  `re-camera-app/scripts/fetch-baseline.sh` clones the community A17 vendor
  tree to `~/micam-ref/` (gitignored; never commit blobs).
