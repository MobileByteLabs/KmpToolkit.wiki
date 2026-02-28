# KMP Toolkit

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/kmp-toolkit)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit)
[![CI](https://github.com/MobileByteLabs/KmpToolkit/actions/workflows/gradle.yml/badge.svg)](https://github.com/MobileByteLabs/KmpToolkit/actions/workflows/gradle.yml)
[![Kotlin](https://img.shields.io/badge/kotlin-2.2.20-blue.svg?logo=kotlin)](http://kotlinlang.org)

Cross-platform utilities for Kotlin Multiplatform. Zero configuration, works immediately on all platforms.

## Installation

```kotlin
commonMain.dependencies {
    implementation("io.github.mobilebytelabs:kmp-toolkit:<version>")
}
```

> Replace `<version>` with the latest version from the [Maven Central](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit) badge above.

## Features

| Feature | Description |
|---------|-------------|
| [[Clipboard]] | Copy, paste, check & clear clipboard |
| [[App Update]] | In-app update checking & store redirect |

## Platform Support

| Platform | Status | Targets |
|----------|:------:|---------|
| Android | ✅ | android |
| iOS | ✅ | iosX64, iosArm64, iosSimulatorArm64 |
| macOS | ✅ | macosX64, macosArm64 |
| JVM | ✅ | jvm |
| Linux | ✅ | linuxX64, linuxArm64 |
| Windows | ✅ | mingwX64 |
| JavaScript | ✅ | js (Browser, Node.js) |
| WebAssembly | ✅ | wasmJs, wasmWasi |
| tvOS | ⚠️ | tvosX64, tvosArm64, tvosSimulatorArm64 |
| watchOS | ⚠️ | watchosX64, watchosArm32, watchosArm64, watchosSimulatorArm64 |

**Legend:** ✅ Full support | ⚠️ Limited (see feature docs)

## Documentation

### Features
- [[Clipboard]] - Cross-platform clipboard operations
- [[App Update]] - In-app update checking & store redirect

### Development
- [[Development Guide]] - Setup, testing, and debugging
- [[Architecture]] - Project structure and design
- [[Publishing]] - Maven Central release process

### Contributing
- [[Adding New Features]] - Step-by-step guide
- [CONTRIBUTING.md](https://github.com/MobileByteLabs/KmpToolkit/blob/development/CONTRIBUTING.md) - General guidelines

## Quick Links

- [GitHub Repository](https://github.com/MobileByteLabs/KmpToolkit)
- [Maven Central](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit)
- [Releases](https://github.com/MobileByteLabs/KmpToolkit/releases)
- [Issues](https://github.com/MobileByteLabs/KmpToolkit/issues)
