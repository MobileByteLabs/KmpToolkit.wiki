# cmp-intent-launcher-compose

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-intent-launcher-compose?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-intent-launcher-compose)

Compose Multiplatform adapter for [[Intent Launcher|Intent-Launcher]] — `@Composable rememberIntentLauncher()` + Material 3 picker UIs.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-intent-launcher:$kmptoolkit")
implementation("io.github.mobilebytelabs:cmp-intent-launcher-compose:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.intentlauncher.compose.*
import com.mobilebytelabs.kmptoolkit.intentlauncher.*

@OptIn(ExperimentalIntentLauncherApi::class)
@Composable
fun MyScreen() {
    val launcher = rememberIntentLauncher()
    val scope = rememberCoroutineScope()

    Button(onClick = {
        scope.launch {
            val result = launcher.launch {
                result(ResultContracts.PickImage)
                type("image/*")
            }
            // result is IntentResult.Ok / Cancelled / Failed
        }
    }) { Text("Pick image") }
}
```

## Material 3 picker UIs

```kotlin
// Dialog variant
var showPicker by remember { mutableStateOf(false) }
if (showPicker) {
    IntentPickerDialog(
        contract = ResultContracts.PickDocument,
        onResult = { /* handle IntentResult */ },
        onDismiss = { showPicker = false },
    )
}

// Bottom-sheet variant
IntentPickerSheet(
    contract = ResultContracts.PickContact,
    onResult = { /* handle */ },
    onDismiss = { /* hide */ },
)
```

## Composables shipped

| Composable | Purpose |
|---|---|
| `rememberIntentLauncher()` | Lifecycle-bound `IntentLauncher` factory |
| `IntentPickerDialog(...)` | Material 3 `AlertDialog`-style picker |
| `IntentPickerSheet(...)` | Material 3 `ModalBottomSheet` picker |

## Platforms

9 Compose-MP targets — Android, iOS, macOS, JVM, JS, wasmJs.
