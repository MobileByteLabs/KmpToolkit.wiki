# cmp-share

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-share?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-share)

Cross-platform share sheet — text / URL / image / file / multi via the OS-native dispatcher on every target.

> Marked `@ExperimentalShareApi` — opt in with `@OptIn(ExperimentalShareApi::class)`.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-share:$kmptoolkit")
```

For Composable APIs, also add [[Share Compose|Share-Compose]].

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.share.*

// Simple payloads
Share.text("Check this out!")
Share.url("https://example.com")
Share.file("/path/to/report.pdf", mimeType = "application/pdf")
Share.image(bytes = pngBytes, mimeType = "image/png", filename = "screenshot.png")

// Multi-payload share
Share.share(SharePayload.Multi(items = listOf(
    SharePayload.Text("Check this out!"),
    SharePayload.File("/path/to/report.pdf", "application/pdf"),
)))
```

All entry points are `suspend` — share-sheet presentation is async on iOS / JS / wasmJs.

## Per-platform dispatch

| Platform | Text | Url | Image | File | Multi |
|---|---|---|---|---|---|
| Android | ✅ ACTION_SEND | ✅ | ✅ | ✅ | ✅ |
| iOS | ✅ UIActivityViewController | ✅ | ✅ | ✅ | ✅ |
| macOS | ✅ NSSharingServicePicker | ✅ | ✅ | ✅ | ✅ |
| JVM Desktop | ⚠️ AWT clipboard | ✅ OS-detect xdg-open / open / start | ⚠️ clipboard | ⚠️ FileDialog | ⚠️ |
| JS / wasmJs | ✅ navigator.share | ✅ | ✅ | ✅ | ✅ |
| tvOS / watchOS | ✅ (Text/Url only) | ✅ | ❌ ADR-09 #1/#2 | ❌ | ❌ |
| Linux | ✅ xclip | ✅ xdg-open | ⚠️ deferred | ✅ | ✅ |
| mingw (Win32) | ✅ clip.exe | ✅ cmd start | ❌ ADR-09 #3 | ❌ | ❌ |

See [docs/inter-app-comms/CAPABILITY_MATRIX.md](https://github.com/MobileByteLabs/KmpToolkit/blob/development/docs/inter-app-comms/CAPABILITY_MATRIX.md) for the authoritative matrix.

## Architecture deferrals

`@ExperimentalShareApi` is retained at v0.4 — Win32 CF_DIB binary clipboard + watchOS binary handoff are documented as ADR-09 WONTFIX-PROVISIONAL. Full architectural rationale: [ADR-09](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-app-intents/adrs/ADR-09-platform-impl-exits.md).

## Platforms

All 19 KMP targets declared. Real impls on 14, architectural `UnsupportedPlatform` on 5 per ADR-09.
