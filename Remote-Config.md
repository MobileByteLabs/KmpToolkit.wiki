# cmp-remote-config

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-remote-config?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-remote-config)

Remote configuration + feature flags for KMP apps.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-remote-config:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.remoteconfig.*

RemoteConfig.init(RemoteConfigConfig(url = "https://your-config-endpoint"))

val isFeatureEnabled: Boolean = RemoteConfig.getBoolean("new_feature", default = false)
val apiUrl: String = RemoteConfig.getString("api_url", default = "https://api.example.com")

// Observe changes
RemoteConfig.values.collect { config -> /* update UI */ }
```

## Platforms

Android · iOS · macOS · JVM Desktop · JS · wasmJs · Linux · Windows.
