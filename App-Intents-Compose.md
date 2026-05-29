# cmp-app-intents-compose

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-app-intents-compose?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-app-intents-compose)

Compose Multiplatform adapter for [[App Intents|App-Intents]] — `@Composable AppIntentsRegistration(config)` lifecycle-wraps `AppIntents.register()`, plus a `AppIntentsRegistry()` Material 3 LazyColumn dev/debug UI.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-app-intents:$kmptoolkit")
implementation("io.github.mobilebytelabs:cmp-app-intents-compose:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.appintents.compose.*
import com.mobilebytelabs.kmptoolkit.appintents.*

@OptIn(ExperimentalAppIntentsApi::class)
@Composable
fun App() {
    val config = remember { appIntents { /* ... */ } }
    // Registers on first composition; cleans up via DisposableEffect.
    AppIntentsRegistration(config)

    // Dev/debug screen — Material 3 LazyColumn listing all registered intents
    // with per-row "Invoke" buttons that call AppIntents.invokeForTesting()
    if (BuildConfig.DEBUG) {
        AppIntentsRegistry(
            modifier = Modifier.fillMaxSize(),
            onInvokeResult = { intentId, result -> println("$intentId → $result") },
        )
    }
}
```

## Composables shipped

| Composable | Purpose |
|---|---|
| `AppIntentsRegistration(config)` | DisposableEffect-wrapped lifecycle registration |
| `AppIntentsRegistry(modifier, onInvokeResult)` | Material 3 LazyColumn debug UI listing registered intents |
| `rememberRegisteredAppIntents(config)` | Stateful registration with recomposition support |

> Production consumers should surface intents via the per-platform OS surfaces (Siri Shortcuts on iOS, Google Assistant via generated `shortcuts.xml` on Android) — `AppIntentsRegistry` is dev/debug only.

## Platforms

9 Compose-MP targets — Android, iOS, macOS, JVM, JS, wasmJs.
