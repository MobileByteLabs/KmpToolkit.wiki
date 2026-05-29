# cmp-deep-link

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-deep-link?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-deep-link)

Unified deep-link handling across all KMP targets. Receives, parses, and routes deep links with a type-safe DSL.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-deep-link:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.deeplink.*

// Receive links
DeepLinkHandler.incoming.collect { link ->
    println("${link.scheme}://${link.host}${link.path}")
}

// Type-safe route matching
val parser = deepLinkParser {
    route<ProductRoute>("/product/{id}")
    route<ProfileRoute>("/user/{username}")
}

val match: ProductRoute? = parser.parse(deepLink)
```

## One-time consumer setup

| Platform | Setup |
|---|---|
| Android   | `ComponentActivity.handleDeepLinkIntent()` extension |
| iOS       | `AppDelegate openURL` / SwiftUI `.onOpenURL` |
| macOS     | AppKit URL event handler |
| JVM       | `DeepLinkHandler.handleLaunchArgs(args)` |
| JS / wasmJs | `DeepLinkHandler.initBrowser()` — auto-listens to `hashchange` + `popstate` |

## Platforms

All 8 — Android, iOS, macOS, JVM, JS, wasmJs, Linux, Windows.
