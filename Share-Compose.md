# cmp-share-compose

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-share-compose?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-share-compose)

Compose Multiplatform adapter for [[Share]] — `@Composable rememberShareLauncher()` + Material 3 `ShareSheet()` + `ShareButton()`.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-share:$kmptoolkit")
implementation("io.github.mobilebytelabs:cmp-share-compose:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.share.compose.*
import com.mobilebytelabs.kmptoolkit.share.SharePayload

@OptIn(ExperimentalShareApi::class)
@Composable
fun MyScreen() {
    val shareLauncher = rememberShareLauncher()

    // Opinionated Material 3 share button
    ShareButton(
        payload = SharePayload.Url("https://example.com"),
    )

    // Or a full bottom-sheet share UI
    var showSheet by remember { mutableStateOf(false) }
    if (showSheet) {
        ShareSheet(
            payload = SharePayload.Text("Look at this!"),
            onDismiss = { showSheet = false },
        )
    }
}
```

## Composables shipped

| Composable | Purpose |
|---|---|
| `rememberShareLauncher()` | Factory returning a lifecycle-bound `Share` proxy |
| `ShareButton(payload)` | Material 3 button — opens the system share sheet on click |
| `ShareSheet(payload, onDismiss)` | Material 3 modal bottom sheet — share-target preview + dispatch |

## Platforms

9 Compose-MP targets — Android, iOS, macOS, JVM, JS, wasmJs.
