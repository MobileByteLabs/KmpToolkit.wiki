# KMP Toolkit Documentation

Cross-platform utilities for Kotlin Multiplatform. Zero configuration, works immediately on all platforms.

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/kmp-toolkit)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit)
[![Kotlin](https://img.shields.io/badge/kotlin-2.2.20-blue.svg?logo=kotlin)](http://kotlinlang.org)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![CI](https://github.com/MobileByteLabs/KmpToolkit/actions/workflows/gradle.yml/badge.svg)](https://github.com/MobileByteLabs/KmpToolkit/actions/workflows/gradle.yml)

## Quick Start

Add the dependency in your `build.gradle.kts`:

```kotlin
commonMain.dependencies {
    implementation("io.github.mobilebytelabs:kmp-toolkit:<version>")
}
```

> Check the Maven Central badge above for the latest version, or visit [Maven Central](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit).

## Features

| Feature | Description | Platforms |
|---------|-------------|-----------|
| [Clipboard](Clipboard) | Copy, paste, check & clear clipboard | All platforms |

## Platform Support

| Platform | Targets |
|----------|---------|
| Android | android |
| iOS | iosX64, iosArm64, iosSimulatorArm64 |
| macOS | macosX64, macosArm64 |
| tvOS | tvosX64, tvosArm64, tvosSimulatorArm64 |
| watchOS | watchosX64, watchosArm32, watchosArm64, watchosSimulatorArm64, watchosDeviceArm64 |
| JVM | jvm |
| Linux | linuxX64, linuxArm64 |
| Windows | mingwX64 |
| JavaScript | js (Browser, Node.js) |
| WebAssembly | wasmJs (Browser, Node.js), wasmWasi (Node.js) |

## Navigation

### Features
- [[Clipboard]] - Cross-platform clipboard operations

### Contributing
- [[Adding New Features]] - Guide for adding new features to the library
- [Contributing Guide](https://github.com/MobileByteLabs/KmpToolkit/blob/development/CONTRIBUTING.md)

### Resources
- [GitHub Repository](https://github.com/MobileByteLabs/KmpToolkit)
- [Maven Central](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit)
- [Releases](https://github.com/MobileByteLabs/KmpToolkit/releases)
