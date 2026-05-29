# cmp-network-monitor-compose

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-network-monitor-compose?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-network-monitor-compose)

Compose Multiplatform extensions for [[Network Monitor|Network-Monitor]] — auto UI switching, offline banners, CompositionLocal support.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-network-monitor:$kmptoolkit")
implementation("io.github.mobilebytelabs:cmp-network-monitor-compose:$kmptoolkit")
```

## Usage

```kotlin
import io.github.mobilebytelabs.kmptoolkit.networkmonitor.compose.*

// Auto-switch between online / offline UI
NetworkAwareContent(
    onlineContent       = { MainContent() },
    offlineContent      = { OfflinePlaceholder() },
    captivePortalContent = { portal -> CaptivePortalBanner(portal.redirectUrl) },
)

// Animated offline banner
ConnectivityBanner()

// Scoped monitor with auto-cleanup
val monitor = rememberScopedNetworkMonitor()
val isOnline by monitor.collectIsOnlineAsState()
```

## API

| Composable / function | Description |
|---|---|
| `NetworkAwareContent(...)` | Auto UI switch (online / offline / captive portal) |
| `ConnectivityBanner(...)` | Animated offline / captive-portal banner |
| `rememberNetworkMonitor(config)` | Singleton-lifecycle monitor |
| `rememberScopedNetworkMonitor(config)` | Per-composition lifecycle |
| `collectIsOnlineAsState()` | `Boolean` state |
| `collectNetworkStatusAsState()` | `NetworkStatus` state |
| `collectNetworkQualityAsState()` | `NetworkQuality` state |
| `LocalNetworkMonitor` | CompositionLocal provider |

## Platforms

9 Compose-MP targets — Android, iOS, macOS, JVM, JS, wasmJs.
