# cmp-intent-launcher

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-intent-launcher?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-intent-launcher)

Typed Android-Intent builder + cross-platform `ActivityResult` contracts + lifecycle-free [[System Intents|System-Intents]].

> Marked `@ExperimentalIntentLauncherApi` — opt in with `@OptIn(ExperimentalIntentLauncherApi::class)`.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-intent-launcher:$kmptoolkit")
```

For Composable launchers, also add [[Intent Launcher Compose|Intent-Launcher-Compose]].

## Imperative usage

```kotlin
import com.mobilebytelabs.kmptoolkit.intentlauncher.*

@OptIn(ExperimentalIntentLauncherApi::class)
suspend fun pickAnImage(): IntentResult {
    val launcher = IntentLauncher()
    return launcher.launch {
        action("android.intent.action.VIEW")
        type("image/*")
        result(ResultContracts.PickImage)
    }
}

// Android escape hatch — call directly from an Activity (no Composable needed)
class MyActivity : ComponentActivity() {
    private val launcher = intentLauncher()
    fun pickDoc() = lifecycleScope.launch {
        val result = launcher.launch { result(ResultContracts.PickDocument); type("application/pdf") }
    }
}
```

## ActivityResult contracts

| Contract | Per-platform mapping |
|---|---|
| `PickImage` | Android `GetContent` · iOS `PHPickerViewController` · JVM `JFileChooser` · JS/wasmJs `<input type=file>` |
| `PickMultipleImages` | Android `GetMultipleContents` · iOS `PHPickerViewController(selectionLimit=0)` |
| `PickDocument` | Android `OpenDocument` · iOS `UIDocumentPickerViewController` (import mode) |
| `PickContact` | Android `PickContact` · iOS `CNContactPickerViewController` |
| `Custom<R>` | Caller-supplied mapper |

## Lifecycle-free SystemIntents (v0.4)

For OS surfaces that don't need ActivityResult round-trips — settings deep-link + save dialog — see [[System Intents|System-Intents]]. Callable from commonMain / DI / non-UI code.

## Per-platform notes

| Platform | Picker contracts | Arbitrary URL |
|---|---|---|
| Android | Full Intent + extras + 4 contracts | `ACTION_VIEW` |
| iOS / macOS | PHPicker, UIDocumentPicker, CNContactPicker | `UIApplication.openURL` |
| JVM Desktop | AWT `FileDialog` (LOAD); `Desktop.browse` for URLs | OS-detect shell |
| JS / wasmJs | `<input type=file>` (user-gesture required) | `window.open` |
| Linux | `zenity` for picker | `xdg-open` |
| Windows (mingw) | ❌ `UnsupportedPlatform` (Win32 cinterop deferred — ADR-09 #8) | `cmd /c start` |
| tvOS / watchOS | ❌ `UnsupportedPlatform` (no native pickers — ADR-09 #5/#6) | iOS-only |

See [docs/inter-app-comms/CAPABILITY_MATRIX.md](https://github.com/MobileByteLabs/KmpToolkit/blob/development/docs/inter-app-comms/CAPABILITY_MATRIX.md) for the full matrix + [ADR-09](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-app-intents/adrs/ADR-09-platform-impl-exits.md) for architectural rationale.

## Platforms

All 19 KMP targets declared. Picker contracts on 8; settings + URL on more.
