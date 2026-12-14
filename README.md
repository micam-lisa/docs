# micam-lisa — organisation documentation

Cross-repo documentation for the MiCam Lisa project: an AOSP camera app for
Xiaomi 11 Lite 5G NE (`lisa`, SM7325) on Android 17, reimplementing the
features of the **community MiCam port for Android 17** (PixelOS `seventeen`
device/vendor trees) with public CameraX/Camera2 APIs.

| Doc | Contents |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | System design, layering, data flow |
| [DEPENDENCY-MAP.md](DEPENDENCY-MAP.md) | Repo graph + Gradle composite wiring |
| [BUILD-GUIDE.md](BUILD-GUIDE.md) | Clone layout, per-repo builds, APK install |
| [PORTING-STATUS.md](PORTING-STATUS.md) | What is implemented / partial / not ported / unverified |
| [LIMITATIONS.md](LIMITATIONS.md) | Known limitations (HAL-private paths, EIS/OIS) |

Reverse-engineering evidence lives in
[`re-camera-app`](https://github.com/micam-lisa/re-camera-app); this repo
holds only org-level synthesis.

## License

Apache-2.0 (documentation).
