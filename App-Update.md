# App Update

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/kmp-toolkit)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit)

Cross-platform in-app update checking and store redirect. Detect when updates are available and prompt users to update seamlessly.

## Quick Start

```kotlin
import com.mobilebytelabs.kmptoolkit.appupdate.*

// Check for updates
val result = AppUpdate.checkForUpdate()
when (result) {
    is UpdateResult.Success -> {
        if (result.updateInfo.isAvailable) {
            println("Update available: ${result.updateInfo.latestVersion}")
        }
    }
    is UpdateResult.NotSupported -> {
        println("Updates not supported: ${result.reason}")
    }
    is UpdateResult.Error -> {
        println("Error: ${result.message}")
    }
    is UpdateResult.Cancelled -> {
        println("Update cancelled")
    }
}

// Get current version
val version = AppUpdate.getCurrentVersion()
println("Current: ${version.versionName}")

// Open store for update
AppUpdate.openStoreForUpdate()
```

## API Reference

### AppUpdate

Main object for update operations.

```kotlin
expect object AppUpdate {
    suspend fun checkForUpdate(config: AppUpdateConfig = AppUpdateConfig.Default): UpdateResult
    fun getCurrentVersion(): AppVersion
    suspend fun startUpdate(updateType: UpdateType = UpdateType.FLEXIBLE, config: AppUpdateConfig = AppUpdateConfig.Default): UpdateResult
    fun openStoreForUpdate(config: AppUpdateConfig = AppUpdateConfig.Default): Boolean
    fun isSupported(): Boolean
}
```

### AppVersion

Represents an application version with semantic versioning.

```kotlin
data class AppVersion(
    val major: Int,
    val minor: Int,
    val patch: Int,
    val versionName: String,
    val versionCode: Long? = null
) : Comparable<AppVersion>

// Parse from string
val version = AppVersion.parse("1.2.3") // -> AppVersion(1, 2, 3, "1.2.3")
val version2 = AppVersion.parse("v2.0")  // -> AppVersion(2, 0, 0, "2.0.0")

// Create directly
val version3 = AppVersion.of(1, 2, 3, versionCode = 10)

// Compare versions
if (currentVersion.isOlderThan(latestVersion)) {
    // Update available
}
```

### UpdateType

```kotlin
enum class UpdateType {
    NONE,      // No update available
    FLEXIBLE,  // Optional update (background download)
    IMMEDIATE  // Required update (blocking)
}
```

### UpdateInfo

```kotlin
data class UpdateInfo(
    val isAvailable: Boolean,
    val currentVersion: AppVersion,
    val latestVersion: AppVersion? = null,
    val updateType: UpdateType = UpdateType.NONE,
    val releaseNotes: String? = null,
    val storeUrl: String? = null
)
```

### UpdateResult

```kotlin
sealed class UpdateResult {
    data class Success(val updateInfo: UpdateInfo) : UpdateResult()
    data object Cancelled : UpdateResult()
    data class Error(val message: String, val cause: Throwable? = null) : UpdateResult()
    data class NotSupported(val reason: String) : UpdateResult()

    val isSuccess: Boolean
    val isUpdateAvailable: Boolean
    fun updateInfoOrNull(): UpdateInfo?
    val errorMessage: String?
}
```

### AppUpdateConfig

```kotlin
data class AppUpdateConfig(
    val packageName: String? = null,        // Android package name
    val appStoreId: String? = null,         // iOS App Store ID
    val customVersionCheckUrl: String? = null,  // Custom version endpoint
    val countryCode: String = "us"          // App Store country
)

// Using builder
val config = AppUpdateConfig.builder()
    .packageName("com.example.app")
    .appStoreId("123456789")
    .countryCode("us")
    .build()
```

## Platform Support

| Platform | Check Updates | Start Update | Open Store | Notes |
|----------|:-------------:|:------------:|:----------:|-------|
| Android | ✅ | ✅ | ✅ | Google Play In-App Updates API |
| iOS | ✅ | ✅ | ✅ | iTunes Lookup API + App Store |
| macOS | ✅ | ✅ | ✅ | iTunes Lookup API + Mac App Store |
| JVM | ✅ | ✅ | ✅ | Custom endpoint required |
| Linux | ❌ | ❌ | ❌ | Use JVM target instead |
| Windows | ❌ | ❌ | ❌ | Use JVM target instead |
| tvOS | ❌ | ❌ | ❌ | Automatic via App Store |
| watchOS | ❌ | ❌ | ❌ | Automatic via paired iPhone |
| JS | ❌ | ❌ | ❌ | Use service workers |
| Wasm | ❌ | ❌ | ❌ | Use service workers |

## Platform-Specific Usage

### Android

Android uses Google Play In-App Updates API. No configuration needed - it auto-detects the package name.

```kotlin
// Check for updates
val result = AppUpdate.checkForUpdate()

// The library uses Play In-App Updates API
// For IMMEDIATE updates, consider using Activity-based flow:
when (val info = result.updateInfoOrNull()) {
    is UpdateInfo -> {
        if (info.updateType == UpdateType.IMMEDIATE) {
            // Critical update - prompt user
            AppUpdate.openStoreForUpdate()
        }
    }
}
```

### iOS / macOS

iOS and macOS use the iTunes Lookup API to check for updates and redirect to the App Store.

```kotlin
// Optional: provide App Store ID for faster lookup
val config = AppUpdateConfig.builder()
    .appStoreId("123456789")
    .countryCode("us")
    .build()

val result = AppUpdate.checkForUpdate(config)
```

### JVM Desktop

JVM requires a custom version check endpoint.

```kotlin
// Configure custom endpoint
val config = AppUpdateConfig.builder()
    .customVersionCheckUrl("https://api.example.com/version")
    .build()

val result = AppUpdate.checkForUpdate(config)
```

**Expected JSON response format:**

```json
{
  "version": "1.2.3",
  "updateType": "FLEXIBLE",
  "releaseNotes": "Bug fixes and improvements",
  "downloadUrl": "https://example.com/download"
}
```

## Usage Examples

### Basic Update Check

```kotlin
suspend fun checkForUpdates() {
    when (val result = AppUpdate.checkForUpdate()) {
        is UpdateResult.Success -> {
            val info = result.updateInfo
            if (info.isAvailable) {
                showUpdateDialog(
                    currentVersion = info.currentVersion.versionName,
                    newVersion = info.latestVersion?.versionName ?: "Unknown",
                    releaseNotes = info.releaseNotes,
                    isRequired = info.updateType == UpdateType.IMMEDIATE
                )
            }
        }
        is UpdateResult.NotSupported -> {
            // Platform doesn't support updates
        }
        is UpdateResult.Error -> {
            // Handle error
            println("Update check failed: ${result.message}")
        }
        is UpdateResult.Cancelled -> {
            // User cancelled
        }
    }
}
```

### Version Comparison

```kotlin
val current = AppVersion.parse("1.2.3")!!
val latest = AppVersion.parse("2.0.0")!!

when {
    current.isOlderThan(latest) -> println("Update available!")
    current.isNewerThan(latest) -> println("You're ahead of release!")
    else -> println("You're up to date!")
}
```

### Conditional Update Prompt

```kotlin
suspend fun smartUpdateCheck() {
    if (!AppUpdate.isSupported()) {
        return // Updates not supported on this platform
    }

    val result = AppUpdate.checkForUpdate()
    if (result.isUpdateAvailable) {
        val info = result.updateInfoOrNull()!!

        when (info.updateType) {
            UpdateType.IMMEDIATE -> {
                // Force update
                showBlockingUpdateScreen()
                AppUpdate.startUpdate(UpdateType.IMMEDIATE)
            }
            UpdateType.FLEXIBLE -> {
                // Optional update
                if (userWantsToUpdate()) {
                    AppUpdate.openStoreForUpdate()
                }
            }
            UpdateType.NONE -> {
                // No update
            }
        }
    }
}
```

## Migration Guide

### From Manual Version Checking

**Before:**
```kotlin
// Manual HTTP request to check version
val response = httpClient.get("https://api.example.com/version")
val latestVersion = parseVersion(response)
if (currentVersion < latestVersion) {
    // Show update dialog
}
```

**After:**
```kotlin
// Using KMP Toolkit
val result = AppUpdate.checkForUpdate()
if (result.isUpdateAvailable) {
    // Show update dialog
}
```

## Troubleshooting

### Android: Update Not Available

- Ensure the app is published on Google Play
- Test with internal testing track
- Check that version code is higher than installed version

### iOS: Version Not Found

- Verify App Store ID is correct
- Check country code matches your App Store region
- New apps may take 24h to appear in iTunes API

### JVM: Connection Failed

- Verify `customVersionCheckUrl` is accessible
- Check JSON response format matches expected schema
- Ensure HTTPS is properly configured

## See Also

- [[Clipboard]] - Cross-platform clipboard operations
- [[Adding New Features]] - Contributing guide
