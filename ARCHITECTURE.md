# Architecture

> **HAL is proprietary Qualcomm/Xiaomi; this project implements an AOSP
> camera app on top of it, not a HAL.** `lisa` (SM7325) has no open-source
> standalone camera HAL: the stack is Qualcomm CamX + Xiaomi chi-cdk
> proprietary binaries. Every existing AOSP port (PixelOS, crDroid, AwakenOS,
> Lisa-Sources) relies on the prebuilt MiuiCamera APK + extracted vendor
> blobs (`proprietary-files.txt`); there is no community/AOSP-tree HAL3 for
> this device, and none will be written here. `micam-lisa` scope is strict:
> an AOSP-compatible camera **app** calling that proprietary HAL via
> Camera2/CameraX, reimplementing stock MiCam features at the app/framework
> layer. Features requiring HAL-private paths (SuperEIS, ArcSoft algorithms,
> MiVi2 pipeline) remain **not ported** unless a software fallback exists —
> the feature matrix in `re-camera-app` marks every row accordingly
> (HAL-private vs. app-layer).

```
┌──────────────────────────────────────────────────────────────┐
│ camera-ui  (org.micam.lisa.camera, Android app, API 37)      │
│  MainActivity: mode chips, lens/res pickers, EIS badge,      │
│  manual sliders, voice shutter, HAL dump dialog              │
└───────┬──────────────────┬──────────────────────┬────────────┘
        │                  │                      │
        ▼                  ▼                      ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────────────┐
│ camera-core   │  │ eis-engine    │  │ device-lisa-config    │
│ CameraX bind, │  │ EisNegotiator │  │ LisaCameraConfig:     │
│ CaptureProbe, │◄─┤ SW gyro EIS,  │  │ lens roles, sensors,  │
│ PostProcess   │  │ EisMath tests │  │ expect. flags/defaults│
└───────┬───────┘  └───────────────┘  └───────────────────────┘
        │  CameraCharacteristics (runtime probe, authoritative)
        ▼
┌──────────────────────────────────────────────────────────────┐
│ lisa HAL (QTI CamX via vendor) behind Camera2/CameraX APIs   │
│ CONTROL_VIDEO_STABILIZATION_MODE / MANUAL_SENSOR / HSR …     │
└──────────────────────────────────────────────────────────────┘
        ▲ evidence only (never a runtime dependency)
┌──────────────────────────────────────────────────────────────┐
│ re-camera-app: community MiCam A17 RE, feature matrix,       │
│ EIS/OIS analysis (PixelOS seventeen baseline)                │
└──────────────────────────────────────────────────────────────┘
```

Design rules:

1. **Probe, don't assume.** Every feature gates on `CameraCharacteristics`
   at runtime (`CapabilityProbe`); the UI explains *why* something is off.
2. **Libraries are device-agnostic** except `device-lisa-config`.
3. **EIS is negotiated, then fallen back honestly.** `EisNegotiator` picks
   HW ON / HW PREVIEW / software gyro compensation; the badge says which.
   SuperEIS (CamX session op mode) is never faked.
4. **No proprietary blobs in any repo.** The community vendor tree is an
   analysis input (`re-camera-app/scripts/fetch-baseline.sh`), fetched
   locally and gitignored everywhere.
5. **App-layer only.** Nothing in this project implements, replaces, or
   claims to implement a camera HAL. All hardware access goes through the
   stock proprietary CamX/chi-cdk HAL via public Camera2/CameraX APIs;
   HAL-private capabilities are negotiated/fallen-back, never emulated.
