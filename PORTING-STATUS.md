# Porting status

> **HAL is proprietary Qualcomm/Xiaomi; this project implements an AOSP
> camera app on top of it, not a HAL.** `lisa` has no open-source standalone
> camera HAL (CamX + chi-cdk binaries; all AOSP ports ship prebuilt MiuiCamera
> + vendor blobs). No from-scratch HAL3 exists or will be attempted. Features
> needing HAL-private paths (SuperEIS, ArcSoft, MiVi2) stay *not ported*
> unless a software fallback exists; the feature matrix marks each row
> HAL-private vs. app-layer.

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

## On-device verification (2026-12-14, real `lisa`)

Evidence bundle: [`verification/lisa-2026-12-14/`](verification/lisa-2026-12-14/README.md).

- Install/launch/preview/still/video: **verified** (fixed APK run 49401168211,
  SHA-256 `299a4bd5…fb00`; first build crash on cameraId selection found+fixed).
- EIS: **verified HW ON** — HAL advertises `[0 1]`, session
  `videoStabilizationMode=[ON]`, negotiator `HARDWARE_ON`; vendor caps
  `previewSupported=1`, `1080p60fpsSupported=1`, `60fpsSupported=0`.
- OIS: **verified absent** — advertised `[0]` only, session `[OFF]`.
- 64MP: max advertised JPEG stream 3472×3472; full-res QCFA not public (as documented).
- Rebind capture-drop follow-up: **closed** — `CaptureQueue` FIFO drain in `camera-core` (CI 49404485386); still-size picker traced as wired + pre-clamp added.
- HAL-class micro-structure A1: feature matrix gained **HAL Dependency Class** for all 40 rows (re-camera-app 3199e5b).
- HAL-class micro-structure A2: on-device **regression checklist** committed (`verification/lisa-2026-12-14/regression-checklist.md`, verified APK `299a4bd5…fb00`).
- HAL-class micro-structure A3: **VendorKeyProbe** table in device-lisa-config (59 inventory keys + 7 dumpsys-verified EIS caps; CI green).
- HAL-class micro-structure A4: **app-layer gap list** in camera-core (5/9 App-Layer rows implemented after Filters; barcode/vlog/documents gaps listed, no HAL-Private work).
- OG MiCam decompile: jadx source map + class/native inventories in re-camera-app (9af7c2d); new repo **`native-ports`** (28 lib specs, DocumentEnhance partial port, CI green).
- Capture robustness: non-blocking bind + OPENING-race retries + watchdog in camera-core (CI green incl. lintDebug gates); on-device re-verification pending device reconnect.
- Barcode/Doc/FPS: ML Kit live-scan mode, document-enhance toggle, AE fps-range slow-mo wiring (camera-core/camera-ui CI green).
- Emulator smoke CI: manual-only — 4× boot timeouts on GitHub free runners incl. API 34 retry (documented in workflow); push gates = build+lint+unit tests (green).
- HAL-gap remake batch (2026-12-15): night MFNR-lite stack (12f), HDR EV-bracket merge, document perspective warp, face smile/beauty/auto-zoom, dolly ramp, clone composite, timelapse MP4 mux — app-layer, device-verified via adb (night/HDR/clone/pano/timelapse-mux/doc/ambi/pro/nightvid-15fps all landed files). Barcode/face analyzer sessions verified via harness (attach/configure PASS); analyzer rotation metadata fixed (sensor-derived); live QR scan + smile/beauty framing await owner-in-front tests. Still HAL-private/not-ported: SuperEIS execution (SW gyro fallback incl. recorded-stream crop verified on device via forced `cmd sw`), HDR10, AI-video pipeline (EIS-force equivalent done), dual-video (concurrent combos absent — probed), Mimoji, Ambilight engine (torch-pulse equivalent done), ASD, vlog editor, ArcSoft gesture (smile trigger equivalent done).
- GCam cross-check (2026-12-15): BSG 9.6 lisa configs confirm EIS-on/OIS-off/1080p30/RAW; AWB+burst(15/12)+slow-mo session IDs extracted to `GcamTunedParams` + analysis doc (re-camera-app 882cd29).
- Camera2 rewrite (2026-12-15): direct Camera2 backend **verified on device via adb control** (still/video/EIS/motion/clone/pano/timelapse/night-merged/HDR/doc/ambilight all exercised; verbose logging on by default). Remaining HAL-private: SuperEIS/HDR10/dual/Mimoji execution (documented).

## Feature status

| Area | Status |
|---|---|
| Feature matrix + EIS/OIS RE | Done (re-camera-app) |
| Photo / Video capture | **Verified on device** (CameraX build 2026-12-14; Camera2 build re-verified 2026-12-15, 3472² still + H.264 videos) |
| Standard HW EIS negotiation | **Verified on device**: HARDWARE_ON, session `[ON]` |
| Software gyro EIS fallback + CSV log | Implemented + unit-tested; preview compensation only |
| SuperEIS / SuperEIS Pro | **Not ported** — CamX-private session op mode; fallback documented |
| OIS | **Verified absent** on device (advertised `[0]`, session `[OFF]`) |
| 64MP capture | Verified: max advertised stream 3472×3472; QCFA remosaic vendor-only |
| Portrait | Software background-blur approximation |
| Night / Pro manual | Manual exposure/ISO via interop when advertised |
| Slow-Mo / Time-Lapse / Panorama | HSR-gated record / 1 fps interval capture / experimental naive stitch |
| Watermark / Voice / Burst / Torch / Zoom | Implemented |
| Documents correction, filters, beauty, hand-gesture, Mimoji, dual-video, dolly-zoom, clone, HDR10 video, AI-video | **Not ported** (proprietary/HAL-private; rationale per matrix row) |
| AOSP ROM priv-app integration | Documented path in camera-ui README; standalone APK is primary |
| On-device verification | **Done 2026-12-14** — see bundle above |
- SuperMoon (10x preset) + FilmDream glow ported (matrix rows 41-42); TimeFreeze covered by burst machinery, Faker unknown/not ported (rows 43-44).
- micam-native repo (2026-12-15): clean-room C++ kernels + JNI for watermark/blur/document/colorfix reversed from stock exports; **JNI verified on device** (harness boxBlur PASS, nativeAvailable=true); no Xiaomi binaries committed anywhere (verified).
- 16 KB alignment (2026-12-15): all 64-bit libs in the app APK verified LOAD-align 0x4000 from CI artifacts (micam-native max-page-size=16384 + packaging alignment).
- Native remake completion (2026-12-15): micam-native gains YUV watermark, LUT/mix blur, doc scan+warp, hand detector (C++ + Kotlin mirrors, JNI-verified on device for blur); gesture trigger wired in camera-core/ui.
- camera2x OSS library (2026-12-15): CameraX-style provider/selector/use-cases over direct Camera2, CI green; TrackFocus AF regions remade in camera-core.
