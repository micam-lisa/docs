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
   **Closed 2026-12-14** (see Follow-ups below), not a verification blocker.

## Follow-ups closed 2026-12-14 (same day)

- **Rebind capture-drop → closed** (`camera-core` 5beeef4, CI run 49404485386):
  `CaptureQueue` (pure logic, JVM-tested) serialises `takePhoto` with
  `bind()` — requests during a rebind or an in-flight capture queue FIFO and
  drain once idle; overflow (>8 pending) rejects explicitly via `onDone(null)`
  instead of vanishing. Public API unchanged; `camera-ui` rebuild green
  (run 49404788678). Instrumented on-device repro of the race is not possible
  headless; manual check: tap shutter during a mode switch — the still now
  lands after the rebind instead of dropping (log tag `CameraCore`:
  `capture queued …` / `draining queued capture …`).
- **CI regression (2026-12-14 evening)**: all verification now also runs in
  GitHub Actions — `camera-ui` emulator-smoke workflow (API 35 google_apis
  x86_64 emulator: install → launch → bind → preview screencap → still via UI
  tap → file assertion) plus `lintDebug` gates in camera-core/camera-ui.
  Emulator results cover app-layer logic only (virtual camera); proprietary
  HAL behaviour (EIS HW ON, OIS absent, vendor caps) remains evidenced by the
  on-device bundle above. On-device re-verification with the queue/watchdog
  builds is still pending a quiet handset window (concurrent manual use kept
  aborting automated captures with `Camera is closed` rebind races — the
  queue drain + retry + watchdog paths were exercised in logcat, with typed
  errors surfacing instead of silent drops).
- **Still-size path → traced, already wired** (`MainActivity.kt:266/280/303`
  picker → `CoreConfig.jpegWidth/Height` → `CameraCore` `ResolutionSelector`):
  no hardcoded size. The 1920×1440 sample was captured on the ultrawide
  selection (advertised max 3280×2464 on id=3) where CameraX resolved the
  closest session-supported size among three concurrent use cases;
  1920×1440 is itself an advertised size, not a fallback constant. `camera-core`
  now additionally pre-clamps the request to advertised JPEG sizes
  (`StillSizeSelector`, unit-tested) so the picker cannot request an
  unadvertised size.

## Withheld artefacts

Screenshots and captured media samples are **not committed** (they show the
device owner's screen content). SHA-256 hashes are recorded in
`screenshot-hashes.txt` / `media-metadata.txt`; full dumpsys captures were
reduced to stabilization-relevant excerpts. No proprietary binaries included.


## Camera2 build addendum (2026-12-15, later same device)

Build: camera-ui run 49567260508, APK SHA-256 `a95bab34…30cb5` — direct
Camera2 backend (CameraX dropped) driven entirely over adb
(`scripts/adb-control.sh` + `Camera2TestActivity` harness, no touch input):

- Harness: `BIND eis1=PASS → STILL eis1=PASS (526,885 B) → VIDEO pass=true
  (486,820 B) → REBIND eis0=PASS → STILL eis0=PASS (513,904 B) → SEQUENCE DONE`
- Adb-command still: `IMG_20261215_144451.jpg` 2,564,434 B, 3472×3472
  (picker size honoured via advertised-size clamp).
- Adb-command video: `VID_20261215_144958.mp4` 5,285,326 B, H.264
  1920×1440 @ ~29.8 fps + AAC, 6.61 s, recorded with negotiator state
  `HARDWARE_ON` (logcat `EisEngine: decision=…HARDWARE_ON…`).
- Media SHA-256: video `c6fbe15d75a706a2…` (5,285,326 B), still
  `41e78b887d9b59a5…` (2,564,434 B) — files withheld like before
  (possible owner screen content); sizes/dimensions above are ffprobe facts.

Bugs found & fixed en route (all CI-green): capture requests missing
Surface targets; recorder size leaking the 3472² still picker (capped
≤1920 box); MediaRecorder prepare crash containment + saver guards;
CalledFromWrongThread on bind-ready UI updates; lens classify threshold
(wide 10.0 diopters misread as macro, roles now [WIDE, FRONT, MACRO,
ULTRAWIDE]); session configure failures resolved via legacy session API +
logical-camera candidates + preview/stream size discipline.


## Camera2 session-fix addendum (2026-12-15, later)

Build: camera-ui run 49578294159, APK SHA-256 `6af4fa2a…10f98` (direct
Camera2 backend). Verified entirely via adb commands (no touch input):

- Still: `IMG_20261215_154153.jpg` (2,525,896 B) via `cmd capture`.
- Video: `VID_20261215_154213.mp4` (3,804,739 B) via `cmd mode VIDEO` +
  `cmd video` toggles; `prepared session mode=VIDEO cam=4` +
  `recording -> …` in logcat.
- Root causes fixed after the earlier Camera2 failures: missing
  `addTarget` on capture requests; recorder inheriting the 3472² still
  size (capped ≤1920 box, lens-aware ≤1280 on UW/macro); preview clamped
  up to multi-MP sizes (now largest ≤1920 box); physical-alias camera ids
  rejecting sessions (logical-first candidates [4,6,0]); binds aborting
  in-flight stills (binds now deferred until captures drain, watchdog
  retries); wrong-thread bind-ready UI updates.
- HEIC: public HEIC sizes empty on AOSP here (vendor scaler configs exist
  in the HAL dump) — toggle falls back to JPEG with honest `.jpg` naming.


## MiCam-specifics batch (2026-12-15, later; build 49582954216)

Verified via adb commands (no touch), all on the Camera2 backend:
motion still+clip, teleprompter toggle, HEIC→JPEG honest fallback
(.jpg naming), night merged stack (`*_night.jpg`, streaming merge),
HDR bracket (`*_hdr.jpg`), clone composite (`*_clone.jpg`), panorama
(`*_stitched.jpg`), timelapse frames (TL_*.jpg), document capture
(Doc=Binary warp path), ambilight-pulse video (4.8 MB mp4).
Verbose logging (`V/` lines) confirmed in logcat during all of the above.


## Software-EIS fallback + dual-video probe (2026-12-15, later)

- Forced SW fallback via adb (`cmd sw on`): negotiator override logged
  (`SOFTWARE_FALLBACK … forced SW fallback via adb cmd sw (HW available:
  HARDWARE_ON)`), gyro compensation started, CSV log written and growing
  (16 KB → 51 KB over ~15 s in `files/eis_logs/`). `cmd sw off` restores
  `HARDWARE_ON` (status confirms). SW path verified on hardware.
- Concurrent-stream probe: `availableConcurrentStreamCombinations` absent
  (count 0) on all 8 cameras → concurrent dual-video sessions are not
  advertised by this HAL build; dual-video stays not-ported (documented).


## Alignment + focus addendum (2026-12-15, later)

- Translational frame alignment (`ShiftAlign`, integer-shift SSD search)
  wired into night-stack and HDR merges; 12-frame aligned night stack
  merged + published (`*_night.jpg`) on device.
- PRO manual focus slider (diopters, 0 = AF) in the Night/Pro panel.
- Still pending owner-in-front tests: barcode live scan (point at a QR
  code), smile trigger, beauty smoothing, auto-zoom framing — all
  compile/unit-verified, analyzer pipelines identical in shape to the
  verified barcode/face plumbing.
