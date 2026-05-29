# cmp-app-intents

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-app-intents?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-app-intents)

Declarative App Intents DSL — SiriKit Shortcuts + Spotlight (iOS 16+) + Android Assistant BIIs + shortcuts.xml codegen.

> Marked `@ExperimentalAppIntentsApi` — opt in with `@OptIn(ExperimentalAppIntentsApi::class)`.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-app-intents:$kmptoolkit")
```

For Composable lifecycle wiring + Material 3 dev UI, also add [[App Intents Compose|App-Intents-Compose]].

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.appintents.*

@OptIn(ExperimentalAppIntentsApi::class)
val config = appIntents {
    intent("openLastInvoice") {
        title = "Open last invoice"
        description = "Opens the most recent invoice in the app"
        bii(AssistantBii.OPEN_APP_FEATURE)
        parameter("invoiceId", type = String::class, required = true)
        perform { params ->
            val id = params["invoiceId"] as String
            navigate(InvoiceRoute(id))
            AppIntentResult.Done
        }
    }
}

AppIntents.register(config)
```

## Per-platform OS surface

| Platform | Surface |
|---|---|
| Android | `shortcuts.xml` capability tags (BIIs) — Google Assistant integration via [`generateShortcutsXml` Gradle task](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-app-intents/README.md) |
| iOS / macOS | SiriKit Shortcuts + Spotlight via `CmpAppIntentBridge.swift` (ship-source file) + auto-generated Swift stubs (`generateSwiftIntents`) |
| tvOS / watchOS | Runtime registry only (no manifest write — ADR-09 #11 architectural deferral) |
| Linux | `$XDG_DATA_HOME/applications/` `.desktop` action handlers |
| Windows (mingw) | `%APPDATA%\cmp-app-intents\manifest.json` (Start Menu shortcuts deferred to Windows CI verification) |
| JVM Desktop | `register()` = no-op (no canonical OS surface; use `invokeForTesting` for dev) |
| JS / wasmJs | `register()` = no-op (PWA shortcuts = future `cmp-pwa-shortcuts` module) |

## Gradle codegen tasks

```kotlin
// build.gradle.kts (consumer)
cmpAppIntents {
    generateShortcuts = true
    shortcutsOutputDir = file("src/main/res/xml")
    generateSwift = true
    swiftOutputDir = file("../iosApp/iosApp/AppIntents/Generated")
}
```

See [`cmp-app-intents/README.md`](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-app-intents/README.md) for the full DSL surface, BII catalog, manifest format, and Swift bridge consumer requirements.

## Platforms

All 19 KMP targets. Real OS-surface integration on Android + iOS + macOS + Linux. Documented architectural deferrals via [ADR-09](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-app-intents/adrs/ADR-09-platform-impl-exits.md).
