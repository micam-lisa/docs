# Regression checklist — `lisa` on-device (run after any camera-core / eis-engine / camera-ui change)

Verified baseline APK: CI run 49401168211 (`camera-ui-debug-apk`),
SHA-256 `299a4bd579ae38dec0a26ed7d2e30b2f36837766b98d4606418498396ee2fb00`.
(First build `a5826a7d…278a` crashed on launch — cameraId selection; see README.)

## Preconditions

- [ ] `adb devices -l` shows `lisa` (`2109119DG`)
- [ ] APK installed: `adb install -r app-debug.apk` → `Success`
      (uninstall first if CI signing key changed:
      `adb uninstall org.micam.lisa.camera`)
- [ ] Permissions granted: CAMERA, RECORD_AUDIO

## Checks (all must pass)

1. **No launch crash** — `am start -n org.micam.lisa.camera/.MainActivity`;
   process stays alive ≥10 s; no `FATAL EXCEPTION` in logcat.
2. **Preview** — viewfinder renders live content (screenshot differs from
   black; compare two screenshots 2 s apart).
3. **Still capture** — shutter tap writes JPEG to `DCIM/MiCamLisa`
   (size > 100 KB, EXIF APP1 present).
4. **Video record** — ≥5 s H.264 recording; `ffprobe` shows
   `codec_name=h264`, duration ≥5 s.
5. **EIS toggle** — enable EIS; badge reads `HW EIS ON` and logcat shows
   `EisEngine: decision=…HARDWARE_ON…controlVideoStabilizationMode=1`;
   `dumpsys media.camera` session shows
   `android.control.videoStabilizationMode [ON]`.
6. **OIS absent** — probe shows `oisModes=[0]` (advertised `[0]` only);
   no OIS capability claimed anywhere in UI/logs.
7. **Rebind queue** — tap shutter during a mode switch: still lands after
   rebind (logcat `capture queued` → `draining queued capture`); no silent drop.
8. **HAL probe sanity** — `CaptureProbe` lists 8 cameras; wide id stabModes
   `[0, 1]`, manual sensor advertised.

## Preferred trigger (no touch input)

```bash
scripts/adb-control.sh status
scripts/adb-control.sh eis on
scripts/adb-control.sh capture
scripts/adb-control.sh mode VIDEO
scripts/adb-control.sh video   # start; again to stop
adb logcat -d -s AdbControl CameraCore EisEngine Camera2Test
```

Or the tap-free harness (bind→still→video→rebind→still, PASS/FAIL lines):

```bash
adb shell am start -n org.micam.lisa.camera/.Camera2TestActivity
adb logcat -s Camera2Test
```

## Evidence to attach per run

`scripts/capture-logcat.sh` output (dumpsys + logcat), `ffprobe` text for the
video, `ls -l DCIM/MiCamLisa`, and the EisEngine decision line. Any failure:
record it as-is (do not flip matrix rows); note the failing step number.


## Results log via tap-free adb control (2026-12-15)

Verified with build `a95bab34…`/`6af4fa2a…`/`49581120936` lineage and harness
`Camera2TestActivity` (JNI probe PASS on `49581084889` successor build):

- [x] 1 No launch crash (bind prepares, pid stable)
- [x] 2 Preview renders (screenshots on device)
- [x] 3 Still capture (3472×3472 + night/HDR/clone/pano/doc files landed)
- [x] 4 Video ≥5 s (H.264+AAC, 6.6 s and 18.9 s takes; timelapse mux mp4)
- [x] 5 EIS HARDWARE_ON (decision + session `[ON]`); SW fallback forced-verify PASS
- [x] 6 OIS absent (advertised `[0]`)
- [x] 7 Rebind queue (queued→drained→landed under concurrent taps; deferred binds)
- [x] 8 HAL probe sanity (8 cameras, roles [WIDE, FRONT, MACRO, ULTRAWIDE])
- [ ] Live QR scan / smile capture / beauty framing — owner-front tests pending
      (analyzer sessions harness-verified; subjects required)

## Results log — full adb regression (2026-12-15 23:11–23:21)

Builds: `camera-core 9b5a9bc` (run 49666958518), `camera-ui f3da835`
(run 49670267693, includes `b5c1cf7` UI deck fix). Method: tap-free adb
commands only; verified by `V/` logcat signatures + files landed in
`DCIM/MiCamLisa`. Zero `FATAL EXCEPTION` across the whole run; app pid
stable. Note: the handset was in active manual use during the run —
extra stills/filters/toggles from physical taps interleaved with the
scripted steps (all exercised the same code paths and landed files);
verification is therefore signature-based, not sequence-exclusive.

- [x] 1 No launch crash (pid stable ≥10 min incl. all mode switches)
- [x] 2 Preview renders (screenshots before/after UI fix compared)
- [x] 3 Stills: back WIDE 3472×3472 (2.86 MB), front cam=1 (0.69 MB);
      filters MONO/SEPIA/VIVID/COOL/WARM/GLOW each landed a file
      (`op=colorFix-native ok=true`); watermark burn (`watermark=true`)
- [x] 4 Video: H.264 1920×1440 + AAC (ffprobe); slow-mo mode recorded
      standard-rate fallback file (true HSR HAL-private)
- [x] 5 EIS: `HARDWARE_ON` decision seen; `cmd sw level=sw` →
      `SOFTWARE_FALLBACK` + gyro CSV growing in `files/eis_logs/`;
      `swfast` + `hw` restore clean
- [x] 6 OIS absent: probe dumps `oisModes=[0]` ×8 cameras
- [x] 7 Rebind queue: `draining queued capture` seen (HEIC capture
      draining after toggle rebind landed as JPEG fallback `.jpg`)
- [x] 8 HAL probe: 8 cameras, roles [WIDE, FRONT, MACRO, ULTRAWIDE]
- [x] Modes: NIGHT (`op=averageStack ok=true frames=12` → `_night.jpg`),
      PORTRAIT (`op=portraitBlur ok=true`), DOC Enhance
      (`op=document-native ok=true`), SUPERMOON (10× preset log),
      PANORAMA (`PANO_…_stitched.jpg`), CLONE (`op=clone` composite),
      TIMEFREEZE (clip + `_freeze.jpg`), TIMELAPSE (`mux done ok=true`,
      mp4 in DCIM), BARCODE mode binds clean, PRO still lands
- [x] Toggles via adb: torch (`buildRequest torch=true`), HDR
      (3 brackets + `op=hdrMerge ok=true`), Motion (still + MOTION clip),
      HEIC fallback, dolly record, ProVid toggle record, Ambilight
      record, AI-video record, NightVid record (14 frames/2.93s this
      run; 15.009fps verified earlier), teleprompter on/off, gesture
      analysis session (no palm in frame — expected), smile/beauty/
      autozoom sessions bind clean (no subject)
- [ ] Live QR scan / smile capture / beauty framing / TrackFocus —
      still 👤 owner-front (subjects required)
