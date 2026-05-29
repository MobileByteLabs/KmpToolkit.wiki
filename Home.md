# KMP Toolkit Wiki

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-clipboard?label=Maven%20Central&color=blue)](https://central.sonatype.com/search?q=g%3Aio.github.mobilebytelabs)
[![CI](https://github.com/MobileByteLabs/KmpToolkit/actions/workflows/gradle.yml/badge.svg)](https://github.com/MobileByteLabs/KmpToolkit/actions/workflows/gradle.yml)
[![Kotlin](https://img.shields.io/badge/kotlin-2.3.10-blue.svg?logo=kotlin)](http://kotlinlang.org)

Production-ready **Kotlin Multiplatform** libraries — one dependency per feature, works out of the box on every platform.

## Quick start

```kotlin
// build.gradle.kts
kotlin {
    sourceSets {
        commonMain.dependencies {
            val kmptoolkit = "LATEST"  // see Maven Central badge above
            implementation("io.github.mobilebytelabs:cmp-clipboard:$kmptoolkit")
            // ... add only what you need
        }
    }
}
```

Each module is independent — pick what you need. See each module page for install + usage.

## Modules

### Core utilities

| Module | Description |
|---|---|
| [[Clipboard]]            | Copy, paste, observe, monitor, URL detect |
| [[Bubble]]               | Floating UI, bubbles, and notifications |
| [[Toast]]                | Toast / Snackbar for Compose Multiplatform |
| [[Open URL\|Open-URL]]   | Open URLs — browser, email, maps, phone, SMS |
| [[Deep Link\|Deep-Link]] | Deep link handling across all KMP targets |
| [[App Update]]           | In-app update checking (GitHub / App Store / Play) |
| [[Remote Config\|Remote-Config]]     | Remote config + feature flags |
| [[Product Tickets\|Product-Tickets]] | In-app feedback + support tickets (Supabase-backed) |
| [[PDF Generator\|PDF-Generator]]     | Cross-platform PDF generation (HTML / Markdown / DSL) |
| [[Firebase Analytics\|Firebase-Analytics]] | Firebase Analytics + performance tracking |

### Networking

| Module | Description |
|---|---|
| [[Network Monitor\|Network-Monitor]]                 | Reactive connectivity monitoring — all 21 KMP targets |
| [[Network Monitor Compose\|Network-Monitor-Compose]] | Compose extensions — NetworkAwareContent + ConnectivityBanner |

### Inter-app communications (v0.4)

| Module | Description |
|---|---|
| [[Share]]                       | Cross-platform share sheet — text / URL / image / file / multi |
| [[Share Compose\|Share-Compose]] | `rememberShareLauncher()` + Material 3 ShareSheet / ShareButton |
| [[Intent Launcher\|Intent-Launcher]]                 | Typed Android-Intent builder + ActivityResult contracts |
| [[Intent Launcher Compose\|Intent-Launcher-Compose]] | `rememberIntentLauncher()` + IntentPickerDialog / Sheet |
| [[System Intents\|System-Intents]]                   | Lifecycle-free `openAppSettings()` + `createDocument()` |
| [[App Intents\|App-Intents]]                         | Declarative App Intents DSL — SiriKit + Assistant BIIs |
| [[App Intents Compose\|App-Intents-Compose]]         | `AppIntentsRegistration` + Material 3 AppIntentsRegistry |

## Platform support

The toolkit targets every platform Kotlin Multiplatform supports. Per-module coverage varies — see each module's page for the authoritative matrix.

| Platform | Status | Targets |
|---|:---:|---|
| Android       | ✅ | androidTarget |
| iOS           | ✅ | iosX64, iosArm64, iosSimulatorArm64 |
| macOS         | ✅ | macosX64, macosArm64 |
| JVM Desktop   | ✅ | jvm |
| JS            | ✅ | js (browser + node) |
| wasmJs        | ✅ | wasmJs (browser + node) |
| Linux         | ✅ | linuxX64, linuxArm64 |
| Windows       | ✅ | mingwX64 |
| tvOS          | ⚠️ | tvosX64, tvosArm64, tvosSimulatorArm64 |
| watchOS       | ⚠️ | watchosX64, watchosArm32, watchosArm64, watchosSimulatorArm64, watchosDeviceArm64 |
| WasmWASI      | ⚠️ | wasmWasi (cmp-network-monitor only) |

**Legend:** ✅ Full · ⚠️ Limited — see [[Platform Matrix\|Platform-Matrix]] for the per-module breakdown.

## Development

- [[Development Guide]] — Setup, testing, debugging
- [[Architecture]] — How the modules are organized
- [[Publishing]] — Release workflow
- [[Adding New Features]] — New-module template + checklist

## Links

- 🏠 [GitHub repo](https://github.com/MobileByteLabs/KmpToolkit)
- 📦 [Maven Central](https://central.sonatype.com/search?q=g%3Aio.github.mobilebytelabs)
- 🚀 [Releases](https://github.com/MobileByteLabs/KmpToolkit/releases)
- 📊 [CAPABILITY_MATRIX (IPC suite)](https://github.com/MobileByteLabs/KmpToolkit/blob/development/docs/inter-app-comms/CAPABILITY_MATRIX.md)
