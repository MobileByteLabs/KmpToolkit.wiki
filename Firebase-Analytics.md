# cmp-firebase-analytics

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-firebase-analytics?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-firebase-analytics)

Firebase Analytics + performance tracking for Kotlin Multiplatform.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-firebase-analytics:$kmptoolkit")
```

## Usage

```kotlin
import io.github.mobilebytelabs.kmptoolkit.analytics.*

val analytics = AnalyticsHelper()

// Events
analytics.logEvent("screen_view", mapOf("screen_name" to "Home"))

// User properties
analytics.setUserId(currentUserId)
analytics.setUserProperty("plan", "premium")

// Lifecycle tracking
val tracker = analytics.lifecycleTracker()
tracker.markAppLaunchStart()
tracker.markAppLaunchComplete()
tracker.markAppBackground()

// Performance traces
val trace = analytics.startTrace("loadHomeData")
loadHomeData()
trace.stop()
```

See [`cmp-firebase-analytics/README.md`](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-firebase-analytics/README.md) for the full API + per-platform setup (`GoogleService-Info.plist` / `google-services.json`).

## Platforms

Android · iOS · macOS · JVM Desktop · JS · wasmJs.
