# Build guide

Prerequisites: JDK 17, Android SDK platform `android-37.0` +
build-tools `37.0.0` (Android 17 / API 37), `adb` for device steps.

```bash
# 1. Sibling checkouts (composite builds need this exact layout)
mkdir micam-lisa && cd micam-lisa
for r in camera-ui camera-core eis-engine device-lisa-config; do
  git clone https://github.com/micam-lisa/$r.git
done

# 2. Unit tests (libraries) — or just watch GitHub Actions per repo
(cd eis-engine && gradle :eis:testDebugUnitTest)
(cd camera-core && gradle :core:testDebugUnitTest)

# 3. App APK (composite build)
cd camera-ui && gradle :app:assembleDebug
# → app/build/outputs/apk/debug/app-debug.apk

# 4. Install + verify on a connected lisa
scripts/install.sh            # build, install, launch
scripts/capture-logcat.sh     # EIS/HAL evidence bundle
```

Notes:

- `compileSdk`/`targetSdk` are **37** (Android 17) in every module;
  `minSdk` is 29. AGP 8.13.2 + Kotlin 2.1.20 + Gradle 8.14.2.
- **CI-first:** every repo builds/tests in GitHub Actions
  (`setup-gradle` 8.14.2 + `setup-android` API 37). No Gradle wrapper is
  committed; local runs use any installed `gradle` 8.14.2
  (`gradle wrapper` generates one if wanted). The camera-ui workflow checks
  out the three library siblings for the composite build and uploads the APK.
- No device was attached during initial development; on-device verification
  (§4) must be run before changing any status in PORTING-STATUS.md to *verified*.
- RE baseline (optional, local only):
  `re-camera-app/scripts/fetch-baseline.sh` clones the community A17 vendor
  tree to `~/micam-ref/` (gitignored; never commit blobs).
