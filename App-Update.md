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
    val iosAppStoreId: String? = null,      // iOS App Store ID
    val macosAppStoreId: String? = null,    // macOS App Store ID (if different)
    val customVersionCheckUrl: String? = null,  // Custom version endpoint
    val countryCode: String = "us",         // App Store country
    val versionResolver: VersionResolver? = null,  // Custom version resolver (v0.5.0+)
    // Platform toggles
    val androidEnabled: Boolean = true,
    val iosEnabled: Boolean = true,
    val macosEnabled: Boolean = true,
    val jvmEnabled: Boolean = true,
    val linuxEnabled: Boolean = true,
    val windowsEnabled: Boolean = true,
    val tvosEnabled: Boolean = false,
    val watchosEnabled: Boolean = false,
    // Platform-specific store URLs
    val windowsStoreUrl: String? = null,    // Microsoft Store URL
    val linuxStoreUrl: String? = null,      // Flathub/Snap Store URL
    val jvmDownloadUrl: String? = null      // Direct download URL
)
```

#### Platform-Specific Builder Methods (v0.5.0+)

The builder provides clean platform-specific configuration:

```kotlin
// Android configuration
val config = AppUpdateConfig.builder()
    .android(packageName = "com.example.app")
    .build()

// iOS configuration
val config = AppUpdateConfig.builder()
    .ios(appStoreId = "123456789", countryCode = "us")
    .build()

// macOS configuration
val config = AppUpdateConfig.builder()
    .macos(appStoreId = "987654321")
    .build()

// JVM Desktop with GitHub releases
val config = AppUpdateConfig.builder()
    .jvm(downloadUrl = "https://example.com/app.jar")
    .github(owner = "myorg", repo = "myapp")
    .build()

// Linux with Flathub
val config = AppUpdateConfig.builder()
    .linux(storeUrl = "https://flathub.org/apps/com.example.app")
    .github(owner = "myorg", repo = "myapp")
    .build()

// Windows with Microsoft Store
val config = AppUpdateConfig.builder()
    .windows(storeUrl = "ms-windows-store://pdp/?ProductId=XXXXX")
    .github(owner = "myorg", repo = "myapp")
    .build()

// Combined multi-platform
val config = AppUpdateConfig.builder()
    .android(packageName = "com.example.app")
    .ios(appStoreId = "123456789")
    .macos(appStoreId = "987654321")
    .jvm(downloadUrl = "https://example.com/app.jar")
    .github(owner = "myorg", repo = "myapp")
    .build()
```

#### Disabling Platforms

```kotlin
// Disable specific platforms
val config = AppUpdateConfig.builder()
    .android(packageName = "com.example.app")
    .ios(appStoreId = "123456789")
    .disableJvm()
    .disableLinux()
    .disableWindows()
    .build()
```

#### Platform Behavior Matrix

| Platform | Required Config | Default | Behavior when Disabled |
|----------|-----------------|---------|------------------------|
| Android | None (auto-detects) | Enabled | Returns `NotSupported` |
| iOS | None (uses bundle ID) | Enabled | Returns `NotSupported` |
| macOS | None (uses bundle ID) | Enabled | Returns `NotSupported` |
| JVM | `versionResolver` or `customVersionCheckUrl` | Enabled | Returns `NotSupported` |
| Linux | `versionResolver` or `customVersionCheckUrl` | Enabled | Returns `NotSupported` |
| Windows | `versionResolver` or `customVersionCheckUrl` | Enabled | Returns `NotSupported` |
| tvOS | None | Disabled | Returns `NotSupported` |
| watchOS | None | Disabled | Returns `NotSupported` |

## Version Resolvers (v0.5.0+)

Version resolvers provide a clean, extensible way to check for updates from any backend. Built-in resolvers are provided for GitHub Releases and Supabase, or you can implement your own.

### VersionResolver Interface

```kotlin
interface VersionResolver {
    suspend fun resolve(): VersionInfo
}

data class VersionInfo(
    val version: String,
    val updateType: UpdateType = UpdateType.FLEXIBLE,
    val releaseNotes: String? = null,
    val downloadUrl: String? = null,
    val storeUrl: String? = null,
    val metadata: Map<String, String> = emptyMap()
)
```

### GitHub Releases Resolver

Fetches version information from GitHub Releases API. Perfect for open-source projects or apps distributed via GitHub.

```kotlin
val config = AppUpdateConfig.builder()
    .github(
        owner = "myorg",
        repo = "myapp",
        token = null,  // Optional: for private repos
        includePreRelease = false
    )
    .build()

val result = AppUpdate.checkForUpdate(config)
```

**How it works:**
- Fetches latest release from `api.github.com/repos/{owner}/{repo}/releases/latest`
- Parses `tag_name` as version (strips 'v' prefix)
- Uses release `body` as release notes
- Auto-detects platform-specific download assets (`.exe`, `.dmg`, `.AppImage`, etc.)

### Supabase Resolver

Fetches version information from a Supabase table. Great for backend-controlled version management.

```kotlin
val config = AppUpdateConfig.builder()
    .supabase(
        projectUrl = "https://your-project.supabase.co",
        anonKey = "your-anon-key",
        tableName = "app_versions"  // default
    )
    .build()

val result = AppUpdate.checkForUpdate(config)
```

**Required Supabase Table Schema:**

```sql
CREATE TABLE app_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    platform TEXT NOT NULL,           -- 'android', 'ios', 'macos', 'jvm', 'linux', 'windows'
    version TEXT NOT NULL,            -- '1.2.3'
    update_type TEXT DEFAULT 'FLEXIBLE',  -- 'FLEXIBLE' or 'IMMEDIATE'
    release_notes TEXT,
    download_url TEXT,
    store_url TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE app_versions ENABLE ROW LEVEL SECURITY;

-- Public read access
CREATE POLICY "Public read access" ON app_versions
    FOR SELECT USING (is_active = true);

-- Insert sample data
INSERT INTO app_versions (platform, version, update_type, release_notes)
VALUES
    ('android', '1.2.0', 'FLEXIBLE', 'Bug fixes and improvements'),
    ('ios', '1.2.0', 'FLEXIBLE', 'Bug fixes and improvements'),
    ('jvm', '1.2.0', 'FLEXIBLE', 'Bug fixes and improvements');
```

### Custom Resolver

Implement `VersionResolver` for any backend:

```kotlin
class MyCustomResolver(
    private val apiUrl: String,
    private val apiKey: String
) : VersionResolver {
    override suspend fun resolve(): VersionInfo {
        // Your HTTP call here
        val response = httpClient.get(apiUrl) {
            header("Authorization", "Bearer $apiKey")
        }

        // Parse response and return VersionInfo
        return VersionInfo(
            version = response.version,
            updateType = UpdateType.valueOf(response.updateType),
            releaseNotes = response.releaseNotes,
            downloadUrl = response.downloadUrl
        )
    }
}

// Use custom resolver
val config = AppUpdateConfig.builder()
    .versionResolver(MyCustomResolver("https://api.example.com/version", "key"))
    .build()
```

### Firebase Remote Config Resolver Example

```kotlin
class FirebaseResolver : VersionResolver {
    override suspend fun resolve(): VersionInfo {
        val remoteConfig = Firebase.remoteConfig
        remoteConfig.fetchAndActivate()

        return VersionInfo(
            version = remoteConfig.getString("latest_version"),
            updateType = UpdateType.valueOf(
                remoteConfig.getString("update_type").uppercase()
            ),
            releaseNotes = remoteConfig.getString("release_notes")
        )
    }
}
```

## Platform Support

| Platform | Check Updates | Start Update | Open Store | Notes |
|----------|:-------------:|:------------:|:----------:|-------|
| Android | ✅ | ✅ | ✅ | Google Play In-App Updates API |
| iOS | ✅ | ✅ | ✅ | iTunes Lookup API + App Store |
| macOS | ✅ | ✅ | ✅ | iTunes Lookup API + Mac App Store |
| JVM | ✅ | ✅ | ✅ | GitHub/Supabase/Custom resolver |
| Linux | ✅ | ❌ | ✅ | GitHub/Supabase resolver + Flathub |
| Windows | ✅ | ❌ | ✅ | GitHub/Supabase resolver + MS Store |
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

JVM desktop apps can use version resolvers for update checking.

```kotlin
// Using GitHub Releases (recommended for open-source)
val config = AppUpdateConfig.builder()
    .jvm(downloadUrl = "https://example.com/app.jar")
    .github(owner = "myorg", repo = "myapp")
    .build()

// Using Supabase (recommended for commercial apps)
val config = AppUpdateConfig.builder()
    .jvm(downloadUrl = "https://example.com/app.jar")
    .supabase(
        projectUrl = "https://your-project.supabase.co",
        anonKey = "your-anon-key"
    )
    .build()

// Using custom version endpoint (legacy)
val config = AppUpdateConfig.builder()
    .customVersionCheckUrl("https://api.example.com/version")
    .build()

val result = AppUpdate.checkForUpdate(config)
```

**Custom endpoint JSON format (legacy):**

```json
{
  "version": "1.2.3",
  "updateType": "FLEXIBLE",
  "releaseNotes": "Bug fixes and improvements",
  "downloadUrl": "https://example.com/download"
}
```

### Linux Desktop

Linux apps can use GitHub or Supabase resolvers with Flathub/Snap Store URLs.

```kotlin
val config = AppUpdateConfig.builder()
    .linux(storeUrl = "https://flathub.org/apps/com.example.app")
    .github(owner = "myorg", repo = "myapp")
    .build()

val result = AppUpdate.checkForUpdate(config)
// Opens Flathub when user chooses to update
AppUpdate.openStoreForUpdate(config)
```

### Windows Desktop

Windows apps can use GitHub or Supabase resolvers with Microsoft Store URLs.

```kotlin
val config = AppUpdateConfig.builder()
    .windows(storeUrl = "ms-windows-store://pdp/?ProductId=XXXXX")
    .github(owner = "myorg", repo = "myapp")
    .build()

val result = AppUpdate.checkForUpdate(config)
// Opens Microsoft Store when user chooses to update
AppUpdate.openStoreForUpdate(config)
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

### GitHub Resolver: Rate Limit

- GitHub API has rate limits (60 requests/hour for unauthenticated)
- Provide a `token` for higher limits (5000 requests/hour)
- Consider caching results in your app

### Supabase Resolver: Query Failed

- Verify `projectUrl` and `anonKey` are correct
- Check that the `app_versions` table exists
- Ensure Row Level Security allows read access
- Verify the `platform` column matches expected values

## See Also

- [[Clipboard]] - Cross-platform clipboard operations
- [[Adding New Features]] - Contributing guide
