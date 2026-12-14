# Porting status

Baseline: community MiCam port for Android 17 (PixelOS `seventeen`),
`com.android.camera` 5.1.001380.0. Full evidence:
[`re-camera-app/docs/feature-matrix.md`](https://github.com/micam-lisa/re-camera-app/blob/main/docs/feature-matrix.md).

| Area | Status |
|---|---|
| Feature matrix + EIS/OIS RE | **Done** (re-camera-app) |
| Photo / Video capture (CameraX) | Implemented, headless-build verified; on-device pending |
| Standard HW EIS negotiation | Implemented (`eis-engine`/`camera-core`); HAL advertising on `lisa` **unverified without a handset** |
| Software gyro EIS fallback + CSV log | Implemented + unit-tested; preview compensation only |
| SuperEIS / SuperEIS Pro | **Not ported** — CamX-private session op mode; fallback above documented |
| OIS | Probed, expected absent on `lisa` main module; never faked |
| 64MP capture | Max advertised JPEG stream picker (QCFA remosaic is vendor-only) |
| Portrait | Software background-blur approximation |
| Night / Pro manual | Manual exposure/ISO via interop when advertised |
| Slow-Mo / Time-Lapse / Panorama | HSR-gated record / 1 fps interval capture / experimental naive stitch |
| Watermark / Voice / Burst / Torch / Zoom | Implemented |
| Documents correction, filters, beauty, hand-gesture, Mimoji, dual-video, dolly-zoom, clone, HDR10 video, AI-video | **Not ported** (proprietary/HAL-private; rationale per matrix row) |
| AOSP ROM priv-app integration | Documented path in camera-ui README; standalone APK is primary |
| On-device verification (install/launch/preview/capture/record/EIS) | **Pending a connected `lisa`** — evidence script ready |
