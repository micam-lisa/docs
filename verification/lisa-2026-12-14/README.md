# On-device verification — lisa, 2026-12-14

Device: Xiaomi 11 Lite 5G NE (`lisa_global`, 2109119DG, SM7325), Android 17
(API 37, build `CP2A.260605.016`). Note: `ro.build.fingerprint` still reports
the stock HyperOS string (`…OS2.0.8.0.UKOMIXM…`) — the AOSP ROM keeps the
stock fingerprint for HAL compatibility; `ro.build.version.release=17` /
`sdk=37` are authoritative. See `device.txt`.

APK: CI artifact `camera-ui-debug-apk` run 49401168211,
SHA-256 `299a4bd579ae38dec0a26ed7d2e30b2f36837766b98d4606418498396ee2fb00`
(first verified build `a5826a7d…278a` crashed on launch — see Failures).

## Results

| Step | Result | Evidence |
|---|---|---|
| Install | ✅ `Success` (after uninstall of prior CI signing key) | `device.txt`, this README |
| Launch | ✅ bound + alive after fix (see Failures for first build) | `logcat-eis.txt`, `hal-probe.txt` |
| Preview | ✅ live viewfinder renders | `screenshot-hashes.txt` (PNGs withheld: owner screen content; hashes recorded) |
| Still capture | ✅ JPEGs in `DCIM/MiCamLisa` (~0.7–1.5 MB); sample 1920×1440, EXIF APP1 present | `media-metadata.txt` |
| Video record | ✅ 18.92 s, H.264 1280×720, ~29.9 fps, 12.1 Mbps (28.6 MB) | `media-metadata.txt` |
| EIS toggle | ✅ negotiator `HARDWARE_ON`, session key `videoStabilizationMode=[ON]`; advertised modes `[0 1]` (no PREVIEW=2), OIS advertised `[0]` only, session `opticalStabilizationMode=[OFF]` | `dumpsys-eis-ON/OFF-excerpts.txt`, `hal-probe.txt` |

HAL facts established on-device (see `hal-probe.txt`): 8 advertised cameras
(0 wide 4.695 mm, 1 front, 2 macro minFocus 33.3, 3 ultrawide 1.65 mm,
4–6 wide aliases, 7 front alias); manual sensor control + RAW advertised on
all; HSR configs present on ids 0/1/7. Vendor caps decoded in dumpsys:
`xiaomi.capabilities.videoStabilization.previewSupported=1`,
`1080p60fpsSupported=1`, `60fpsSupported=0`, `quality=[5,30,6,30,8,30]`.
Note the public `availableVideoStabilizationModes=[0 1]` lacks
PREVIEW_STABILIZATION (2) despite the vendor preview cap — HW ON is the
correct negotiated path. Max advertised JPEG stream is 3472×3472 (12 MP
class); no 64 MP full-res stream is advertised through the public API
(QCFA session mode remains vendor-only, as documented).

## Failures found & fixed during verification (honest log)

1. **Launch crash (first CI APK `a5826a7d…`)**: `IllegalArgumentException:
   No available camera can be found` at `CameraCore.bind` — the cameraId
   filter matched no CameraX-visible camera (CameraManager lists 8 ids;
   CameraX exposes a subset: logical 0/1/7 per `dumpsys media.camera`) and
   the throw escaped error handling. Fixed in `camera-core` (resolve via
   `Camera2CameraInfo.from`, facing fallback, contained failures), rebuilt
   via Actions (run 49401168211) — all steps above pass on the fixed build.
2. **Short video takes (0.87 s / 4.43 s)**: the handset was simultaneously
   in active manual use; stop-taps landed early. Final clean take: 18.92 s.
3. **Rebind churn**: spinner/mode changes rebind the session (rapid
   CONNECT/DISCONNECT in dumpsys); captures issued mid-rebind can drop.
   Noted as a UX/perf follow-up, not a verification blocker.

## Withheld artefacts

Screenshots and captured media samples are **not committed** (they show the
device owner's screen content). SHA-256 hashes are recorded in
`screenshot-hashes.txt` / `media-metadata.txt`; full dumpsys captures were
reduced to stabilization-relevant excerpts. No proprietary binaries included.
