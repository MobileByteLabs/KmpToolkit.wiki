# cmp-toast

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-toast?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-toast)

Toast and Snackbar for **Compose Multiplatform** — zero setup.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-toast:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.toast.*

@Composable
fun MyScreen() {
    val toastState = rememberToastHostState()
    val scope = rememberCoroutineScope()

    Box(Modifier.fillMaxSize()) {
        Button(onClick = {
            scope.launch {
                toastState.showToast(
                    message = "Saved!",
                    duration = ToastDuration.SHORT,
                    style = ToastStyle.SUCCESS,
                )
            }
        }) { Text("Save") }

        ToastHost(hostState = toastState)
    }
}
```

## Knobs

| Field | Values |
|---|---|
| **Duration** | `SHORT` · `MEDIUM` · `LONG` · `INDEFINITE` |
| **Style** | `DEFAULT` · `SUCCESS` · `ERROR` · `WARNING` · `INFO` |
| **Position** | `TOP` · `CENTER` · `BOTTOM` |

## Platforms

Android · iOS · macOS · JVM Desktop. Not targeted on JS / wasmJs / Linux / mingw / tvOS / watchOS.
