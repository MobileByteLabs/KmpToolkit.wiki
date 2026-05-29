# SystemIntents (v0.4)

Lifecycle-free system-level intents — part of [[Intent Launcher|Intent-Launcher]] (`io.github.mobilebytelabs:cmp-intent-launcher`).

> Marked `@ExperimentalIntentLauncherApi` — opt in with `@OptIn(ExperimentalIntentLauncherApi::class)`.

Unlike `IntentLauncher` (which needs a Composable / `ActivityResultLauncher`), `SystemIntents` is callable from **commonMain / DI graphs / non-UI code**. Android Context is auto-injected via the library's bundled `IntentLauncherInitProvider`; SAF round-trips run through a library-bundled invisible proxy Activity.

## Install

Comes with `cmp-intent-launcher`:

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-intent-launcher:$kmptoolkit")
```

No consumer-side AndroidManifest edits needed — the library merges `IntentLauncherInitProvider` + `CreateDocumentProxyActivity` declarations automatically.

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.intentlauncher.SystemIntents
import com.mobilebytelabs.kmptoolkit.intentlauncher.IntentResult

@OptIn(ExperimentalIntentLauncherApi::class)
suspend fun openSettings() {
    when (val r = SystemIntents.openAppSettings()) {
        is IntentResult.Ok        -> { /* settings opened */ }
        is IntentResult.Failed    -> { /* Unsupported on JS/wasmJs/tvOS/watchOS */ }
        IntentResult.Cancelled    -> { /* not used by openAppSettings */ }
    }
}

@OptIn(ExperimentalIntentLauncherApi::class)
suspend fun saveReport() {
    val r = SystemIntents.createDocument(
        suggestedName = "report.pdf",
        mimeType = "application/pdf",
    )
    if (r is IntentResult.Ok) {
        val uri = r.data?.uri  // platform-native URI to write to
    }
}
```

## Per-platform behaviour

| Method | Android | iOS | macOS | JVM | Linux | Windows | JS / wasmJs | tvOS / watchOS |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| `openAppSettings` | ✅ ACTION_APPLICATION_DETAILS_SETTINGS | ✅ openSettingsURLString | ✅ x-apple.systempreferences | ✅ OS-aware shell | ✅ gnome-control-center → kcmshell5 → xdg-open | ✅ ms-settings:appsfeatures | ❌ Unsupported | ❌ Unsupported |
| `createDocument` | ✅ Proxy Activity + SAF | ✅ UIDocumentPickerViewController (ExportToService) | ✅ NSSavePanel | ✅ JFileChooser (headless-safe) | ✅ zenity --save | ❌ Unsupported (ADR-09 #13) | ✅ window.showSaveFilePicker (Chromium only) | ❌ Unsupported |

## Why this exists

Pure-commonMain consumers (e.g. cross-platform `IntentManager` interfaces, DI-resolved managers) couldn't reach OS settings + save-dialog surfaces with the existing Composable-bound `IntentLauncher`. `SystemIntents` closes that gap with a lifecycle-free API + library-managed proxies.

## ADR-09 cross-references

- #13 — mingw `createDocument` `UnsupportedPlatform` (needs Win32 `GetSaveFileNameW` cinterop)
- #14 — tvOS / watchOS — architectural (no Settings deep-link, no document picker)
- #15 — JS / wasmJs `openAppSettings` — architectural (browsers have no app-scoped settings)

Full rationale: [ADR-09](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-app-intents/adrs/ADR-09-platform-impl-exits.md).
