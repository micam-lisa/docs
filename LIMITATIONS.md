# Known limitations

1. **SuperEIS/SuperEIS Pro cannot be reproduced publicly.** Stock MiCam
   selects `SESSION_OPERATION_MODE_VIDEO_SUPEREIS(_PRO)` CamX session modes
   with in-HAL gyro processing. Third-party apps get standard
   `CONTROL_VIDEO_STABILIZATION_MODE` (when the HAL advertises it) plus the
   `eis-engine` software gyro fallback (preview compensation + CSV log).
2. **OIS is probe-and-disable.** The `lisa` main module shows no OIS
   actuator in the community firmware inventory; if a HAL build advertises
   `LENS_INFO_AVAILABLE_OPTICAL_STABILIZATION` the UI enables it, otherwise
   it reports unavailable. Nothing claims OIS support.
3. **MiVi2/algoup pipeline is priv-app + campostproc-HAL only** (MFNR,
   Super Night fusion, bokeh ISP nodes). Our equivalents are single-frame
   capture, manual long exposure, and software blur — quality differs.
4. **64MP means "largest advertised stream"**, not QCFA remosaic.
5. **Portrait blur assumes a centred subject** (ellipse composite); no depth
   stream is required or faked.
6. **Slow motion** records at the best rate the HAL advertises via standard
   recorder settings; no constrained-HSR session is forced when `HSR`
   configs are empty (UI says so explicitly).
7. **Panorama stitching is a naive overlap blend** (experimental), not the
   stock CamX pano pipeline.
8. **Not ported at all** (feature-matrix rows marked No): Documents
   perspective correction, hand-gesture shutter (ArcSoft), filters/beauty
   SDKs, Mimoji, Ambilight, dual video, dolly-zoom, clone, vlog editor,
   HDR10 video, AI video enhanced, AI scene detection, auto-zoom tracking.
9. **On-device verification is pending** a connected `lisa` handset; until
   then HAL-advertising claims stay at "implemented + probe-gated".
