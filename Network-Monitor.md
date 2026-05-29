# cmp-network-monitor

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-network-monitor?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-network-monitor)

Reactive network connectivity monitoring for **all 21 KMP targets** — push-based on mobile, adaptive polling on desktop/native. Zero config — Android auto-init via ContentProvider.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-network-monitor:$kmptoolkit")
```

## Usage

```kotlin
import io.github.mobilebytelabs.kmptoolkit.networkmonitor.*

val monitor = createNetworkMonitor()

// Observe connectivity
monitor.isOnline.collect { online -> updateUI(online) }

// Rich status
monitor.networkStatus.collect { status ->
    when (status) {
        is NetworkStatus.Available     -> println("Online via ${status.info.type}")
        is NetworkStatus.CaptivePortal -> showLoginPrompt(status.redirectUrl)
        is NetworkStatus.Unavailable   -> showOfflineBanner()
    }
}

// Convenience extensions
monitor.requireOnline()                              // throws if offline
monitor.ensureOnline()                               // suspends until online
monitor.ifOnline { api.fetchData() }                 // conditional execution
monitor.retryOnReconnect(maxRetries = 3) { api.upload(payload) }
```

## Quality + change events

| API | Description |
|---|---|
| `networkQuality(): Flow<NetworkQuality>` | Excellent / Good / Fair / Poor / Offline |
| `networkChanges: SharedFlow<NetworkChangeEvent>` | Discrete transition events |
| `FakeNetworkMonitor()` | Test double — state + event history |

## Per-platform implementation

| Platform | API | Type |
|---|---|:--:|
| Android | ConnectivityManager + NetworkCallback | Push |
| iOS / macOS / tvOS / watchOS | NWPathMonitor | Push |
| JVM Desktop | NetworkInterface + HTTP HEAD + adaptive polling | Poll |
| JS / wasmJs | `navigator.onLine` + events | Push |
| Linux | `/sys/class/net` + adaptive polling | Poll |
| Windows (mingw) | Winsock2 + adaptive polling | Poll |

See [`docs/network-monitor/`](https://github.com/MobileByteLabs/KmpToolkit/tree/development/docs/network-monitor) for full per-platform notes.

## Platforms

All 21 — Android, iOS, macOS, JVM, JS, wasmJs, Linux, Windows, tvOS, watchOS, WasmWASI.
