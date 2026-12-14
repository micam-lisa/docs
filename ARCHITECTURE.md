# Architecture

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
