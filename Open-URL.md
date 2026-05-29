# cmp-open-url

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-open-url?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-open-url)

Open any URL cross-platform — browser, email, maps, phone, SMS, or custom schemes.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-open-url:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.openurl.*

UrlOpener.open("https://example.com")
UrlOpener.open("mailto:hello@example.com")
UrlOpener.open("tel:+1234567890")
UrlOpener.open("geo:37.7749,-122.4194")
UrlOpener.open("sms:+1234567890")
```

No platform configuration needed.

## Platforms

Android · iOS · macOS · JVM Desktop · JS · wasmJs · Linux · Windows (mingwX64).
