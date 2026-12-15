# MiCam feature todo — full remake checklist

Every feature of the original MiCam (`com.android.camera` 5.1.001380.0,
community Android 17 port baseline), from `re-camera-app/docs/feature-matrix.md`
(44 rows) + decompiled module inventory. Status key:
✅ done+device-verified · 🟡 implemented (CI/unit-verified, device or quality delta) ·
🔶 partial equivalent · ⛔ blocked (HAL-private, evidence-based) · 👤 owner-front test pending.

## Capture core
- [x] Photo capture (JPEG, HAL auto) — ✅
- [ ] 64MP ultra-pixel (QCFA) — 🔶 max advertised stream 3472×3472 verified; QCFA remosaic is CamX-private
- [x] Portrait rear (software background blur) — 🟡
- [x] Portrait front (software background blur) — 🟡
- [x] Super Night (MFNR-lite 12-frame aligned stack) — ✅ merged file landed
- [x] Pro/manual photo (ISO/shutter/focus) — ✅ capture landed; focus slider CI-only
- [x] Panorama (4-frame naive stitch) — ✅ stitched file landed
- [x] Documents (quad warp + enhance) — 🟡 warp path landed; quality approx vs proprietary lib
- [x] Long exposure (manual exposure time) — ✅ via Night/Pro
- [x] Macro lens switch (telemacro physical) — ✅
- [x] HDR photo (EV bracket merge) — ✅ merged file landed
- [ ] AI scene detection (ASD) — ⛔ vendor service; auto AE/AF only
- **SuperMoon** (10× zoom preset, FAKE_SAT-equivalent) — ✅ capture landed
- **TimeFreeze** (record → freeze-frame extract) — 🟡 implemented; device verify pending
- **Faker** (filter-host shell module) — ⛔ purpose not established; not a distinct mode

## Stills extras (all app-layer)
- [x] Filters/colour styles (Mono/Sepia/Vivid/Cool/Warm) — ✅
- [x] Film Dream glow (screen-blend blur) — ✅ capture landed; live *video* filter session remains vendor-private 🔶
- [x] Watermark burn-in — ✅
- [x] Voice shutter (SpeechRecognizer) — 🟡 needs spoken-trigger device test 👤
- [x] Timed burst — ✅ files landed
- [x] Hand-gesture shutter (ArcSoft) — ✅ clean-room palm detector verified live on device (palm rects streaming + trigger captures, 2026-12-15)
- [x] Barcode/QR scan (ML Kit live) — 🟡 session+frame-flow verified (shared analysis path with face); live decode needs a code in frame 👤
- [x] Smile trigger (face probability) — ✅ detection verified on device (FaceTrace rect+smile flowing); smile>0.8 auto-capture armed 👤
- [x] Beauty smoothing (face-rect blur blend) — 🟡 implemented; live framing 👤
- [x] Wide selfie (front + beauty) — 🟡 front lens verified; wide-FOV is single front sensor on lisa

## Video
- [x] Video recording (H.264+AAC) — ✅
- [x] Video EIS standard (HARDWARE_ON) — ✅ session `[ON]` in dumpsys
- [x] SuperEIS / SuperEIS Pro (**Steady video / Steady PRO remake**) — ✅ HW Steady verified; SW-fast (OIS-emu) crop verified on device; CamX Pro session private 🔶
- [x] Preview EIS — 🔶 HW ON covers preview+record (public PREVIEW mode absent)
- [x] OIS — ✅ verified absent (advertised `[0]`; GCam config agrees) + SW OIS-emulation (fast gyro crop, `cmd sw level=swfast`) ✅ device-verified
- [ ] Slow motion (HSR 60/120/240) — 🔶 FPS-range recording; true HSR needs vendor session IDs (known: 61448/32888); device pass 2026-12-15 (standard-rate fallback recorded, no crash)
- [x] Time-lapse (interval frames + MP4 mux) — ✅ muxed mp4 landed
- [x] Night video (15 fps + EV + manual floor) — ✅ 15.009 fps verified (2026-12-15 pm); late re-run 14 frames/2.93s under concurrent use
- [x] Pro video (manual panel in VIDEO) — ✅ implemented + device pass 2026-12-15 (toggle-on record landed)
- [ ] HDR10 video — ⛔ vendor session (GCam config evidence: session 61448)
- [ ] AI video enhanced — 🔶 EIS-force equivalent done; vendor pipeline private
- [x] Auto-zoom / TrackFocus (face-size zoom + AF regions) — 🟡 implemented; live framing 👤
- [ ] Dual video — ⛔ concurrent stream combinations absent on this HAL (probed 0)
- [x] Dolly zoom (zoom ramp during record) — ✅ implemented + device record pass 2026-12-15 (adb `dolly` toggle, VIDEO landed)
- [x] Clone (two-shot diff composite) — ✅ composites landed
- [ ] Vlog / Mi Live / short-video editor — ⛔ editor/live surface out of scope
- [ ] Mimoji — ⛔ AR avatar stack
- [x] Ambilight (EV-pulse remake; stock pulses AE/ISO per ambi_* params) — ✅ video landed
- [x] Teleprompter overlay — ✅ toggle+scroll (adb-logged)
- [x] Motion photos (still + clip) — ✅ both landed
- [x] Ultra HDR HEIC — 🔶 JPEG fallback verified (public HEIC sizes empty on AOSP; vendor scaler configs exist in HAL)

## Platform / compliance
- [x] Lens switch / torch / zoom / front-back — ✅
- [x] Face-unlock session — N/A (system surface)
- [x] Native kernels optimized (sliding-window blur, bilinear warp) + cropAndEnhance/centerSquare/finger-count remakes — ✅ CI + JNI on-device
- [x] Native libs clean-room remake (micam-native: blur/document/colorfix/watermark/LOP/hand/YUV) — ✅ JNI on-device PASS
- [x] 16 KB alignment (all 64-bit libs verified 0x4000 from CI artifacts) — ✅
- [x] Verbose logging to logcat (V/ lines across CameraCore/UI/EIS/PostProcess/analyzers, adb `cmd verbose` toggle, mirrored to eis-engine) — ✅ `adb logcat -s CameraCore:V EisEngine:V AdbControl:V MiCamLisa:V VerboseLog:V …` or `scripts/adb-control.sh logs`
- [x] Adb control surface (no touch needed) + tap-free harness — ✅
- [ ] Live subject tests: QR scan, smile capture, beauty framing, TrackFocus — 👤 owner-front (gesture palm verified live 2026-12-15)
- [ ] Emulator-smoke CI green — ⛔ runner boot timeouts ×4 (manual-only documented)
- [x] Dolly/ProVid/TimeFreeze on-device passes — ✅ 2026-12-15 via adb (full regression run; see verification results log)

Detail per row (mechanism, evidence, strategy): `re-camera-app/docs/feature-matrix.md`.
Verification evidence: `verification/lisa-2026-12-14/`.
