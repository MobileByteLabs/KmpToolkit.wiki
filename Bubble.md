# cmp-bubble

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-bubble?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-bubble)

Cross-platform floating UI, bubbles, and notifications.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-bubble:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.bubble.*

val bubble = createBubble()

bubble.show(
    title = "Download Complete",
    message = "video.mp4 saved",
    actions = listOf(
        BubbleAction("Open") { openFile() },
        BubbleAction("Share") { shareFile() },
    ),
)
```

## Platform behaviour

| Platform | Implementation |
|---|---|
| Android 10+ | Bubbles API |
| Android < 10 | Notification fallback |
| iOS / macOS | `UNUserNotificationCenter` banners |
| JVM Desktop | System tray |
| JS / wasmJs | Browser `Notification` API |

> Not targeted: Linux, mingw, tvOS, watchOS.
