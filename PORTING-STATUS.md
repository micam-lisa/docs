# Porting status

Baseline: community MiCam port for Android 17 (PixelOS `seventeen`),
`com.android.camera` 5.1.001380.0. Full evidence:
[`re-camera-app/docs/feature-matrix.md`](https://github.com/micam-lisa/re-camera-app/blob/main/docs/feature-matrix.md).

## CI evidence (all builds run in GitHub Actions)

| Repo | Latest green run | Notes |
|---|---|---|
| `eis-engine` | [#49397363566](https://github.com/micam-lisa/eis-engine/actions/runs/49397363566) success | unit tests + AAR |
| `device-lisa-config` | [#49397350588](https://github.com/micam-lisa/device-lisa-config/actions/runs/49397350588) success | unit tests + AAR |
| `camera-core` | [#49399232986](https://github.com/micam-lisa/camera-core/actions/runs/49399232986) success | unit tests + AAR |
| `camera-ui` | [#49399271345](https://github.com/micam-lisa/camera-ui/actions/runs/49399271345) success | composite build, `camera-ui-debug-apk` artifact 3.9 MB, SHA-256 `a5826a7d48f73f80a570ba303869ba77729f59eb5ac0163e2511bb4a7027938a` |

Builds use `gradle/actions/setup-gradle` (Gradle 8.14.2) +
`android-actions/setup-android` (platform `android-37.0`, build-tools
`37.0.0`); no local Gradle build is required or used for verification.

## Feature status

| Area | Status |
|---|---|
| Feature matrix + EIS/OIS RE | Done (re-camera-app) |
| Photo / Video capture (CameraX) | Implemented, CI-build verified; on-device pending |
| Standard HW EIS negotiation | Implemented; HAL advertising on `lisa` unverified without a handset |
| Software gyro EIS fallback + CSV log | Implemented + unit-tested; preview compensation only |
| SuperEIS / SuperEIS Pro | **Not ported** — CamX-private session op mode; fallback documented |
| OIS | Probed, expected absent on `lisa` main module; never faked |
| 64MP capture | Max advertised JPEG stream picker (QCFA remosaic is vendor-only) |
| Portrait | Software background-blur approximation |
| Night / Pro manual | Manual exposure/ISO via interop when advertised |
| Slow-Mo / Time-Lapse / Panorama | HSR-gated record / 1 fps interval capture / experimental naive stitch |
| Watermark / Voice / Burst / Torch / Zoom | Implemented |
| Documents correction, filters, beauty, hand-gesture, Mimoji, dual-video, dolly-zoom, clone, HDR10 video, AI-video | **Not ported** (proprietary/HAL-private; rationale per matrix row) |
| AOSP ROM priv-app integration | Documented path in camera-ui README; standalone APK is primary |
| On-device verification | Pending a connected `lisa` — evidence script ready |
