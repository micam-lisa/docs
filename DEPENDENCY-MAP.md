# Dependency map

## Repo graph

| Repo | Type | Depends on | Consumed by |
|---|---|---|---|
| `re-camera-app` | docs/scripts | — (analysis only) | humans; matrix drives all code |
| `device-lisa-config` | Android library `:lisaconfig` | androidx core/annotation | `camera-ui` |
| `eis-engine` | Android library `:eis` | androidx core/annotation | `camera-ui` |
| `camera-core` | Android library `:core` | direct Camera2 (framework), core-ktx, ML Kit barcode/face | `camera-ui` |
| `camera-ui` | Android app `:app` | all three libraries | end users / ROMs |
| `docs` | docs | — | humans |
| `.github` | org config | — | GitHub UX/CI templates |

Libraries do **not** depend on each other (no cycles): `camera-core` accepts
an already-negotiated EIS mode int; `camera-ui` wires negotiator → core.

## Wiring mechanism

Gradle **composite builds** (no published artefacts required):

```kotlin
// camera-ui/settings.gradle.kts
includeBuild("../camera-core") {
    dependencySubstitution {
        substitute(module("org.micam.lisa:camera-core")).using(project(":core"))
    }
}
includeBuild("../eis-engine") { /* … -> project(":eis") */ }
includeBuild("../device-lisa-config") { /* … -> project(":lisaconfig") */ }
```

Each library is also standalone-buildable (`./gradlew :core:assembleRelease`
etc. inside its own repo). To vendor into a ROM build instead, publish with
`publishToMavenLocal` and drop the composite blocks — coordinates are
`org.micam.lisa:{camera-core,eis-engine,device-lisa-config}:1.0.0`.

## Clone layout (required for composite builds)

```
micam-lisa/
├── camera-ui/            ← build here: ./gradlew :app:assembleDebug
├── camera-core/
├── eis-engine/
└── device-lisa-config/
```
