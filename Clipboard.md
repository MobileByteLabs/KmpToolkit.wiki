# Clipboard

Cross-platform clipboard operations with zero configuration. Copy, paste, check, and clear clipboard content across all supported platforms.

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/kmp-toolkit)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit)

## Installation

Add the dependency in your shared module's `build.gradle.kts`:

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("io.github.mobilebytelabs:kmp-toolkit:<version>")
        }
    }
}
```

> Replace `<version>` with the latest version from the badge above or [Maven Central](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit).

**No additional setup required!** The library automatically initializes on all platforms.

## API Reference

### Functions

| Function | Description | Returns |
|----------|-------------|---------|
| `copyToClipboard(text: String)` | Copies text to clipboard | `Boolean` - success status |
| `getFromClipboard()` | Reads text from clipboard | `String?` - clipboard content or null |
| `hasClipboardText()` | Checks if clipboard has text | `Boolean` |
| `clearClipboard()` | Clears clipboard content | `Unit` |

## Usage Examples

### Basic Copy and Paste

```kotlin
import com.mobilebytelabs.kmptoolkit.clipboard.copyToClipboard
import com.mobilebytelabs.kmptoolkit.clipboard.getFromClipboard

// Copy text to clipboard
val success = copyToClipboard("Hello, World!")
if (success) {
    println("Text copied!")
}

// Read text from clipboard
val text = getFromClipboard()
text?.let {
    println("Clipboard contains: $it")
} ?: println("Clipboard is empty")
```

### Check Before Paste

```kotlin
import com.mobilebytelabs.kmptoolkit.clipboard.hasClipboardText
import com.mobilebytelabs.kmptoolkit.clipboard.getFromClipboard

// Check if clipboard has content before reading
if (hasClipboardText()) {
    val content = getFromClipboard()
    processContent(content)
}
```

### Clear Sensitive Data

```kotlin
import com.mobilebytelabs.kmptoolkit.clipboard.copyToClipboard
import com.mobilebytelabs.kmptoolkit.clipboard.clearClipboard

// Copy password temporarily
copyToClipboard(password)

// Clear after use (e.g., after a delay)
clearClipboard()
```

### Compose Multiplatform Example

```kotlin
import androidx.compose.material3.*
import androidx.compose.runtime.*
import com.mobilebytelabs.kmptoolkit.clipboard.*

@Composable
fun ClipboardDemo() {
    var text by remember { mutableStateOf("") }
    var clipboardContent by remember { mutableStateOf<String?>(null) }

    Column {
        TextField(
            value = text,
            onValueChange = { text = it },
            label = { Text("Enter text") }
        )

        Row {
            Button(onClick = {
                copyToClipboard(text)
            }) {
                Text("Copy")
            }

            Button(onClick = {
                clipboardContent = getFromClipboard()
            }) {
                Text("Paste")
            }

            Button(onClick = {
                clearClipboard()
                clipboardContent = null
            }) {
                Text("Clear")
            }
        }

        clipboardContent?.let {
            Text("Clipboard: $it")
        }
    }
}
```

## Platform Support

| Platform | Copy | Read | Check | Clear | Notes |
|----------|:----:|:----:|:-----:|:-----:|-------|
| Android | ✅ | ✅ | ✅ | ✅ | Auto-initialized via ContentProvider |
| iOS | ✅ | ✅ | ✅ | ✅ | Uses UIPasteboard |
| macOS | ✅ | ✅ | ✅ | ✅ | Uses NSPasteboard |
| tvOS | ⚠️ | ⚠️ | ⚠️ | ⚠️ | No-op (tvOS has no clipboard API) |
| watchOS | ⚠️ | ⚠️ | ⚠️ | ⚠️ | No-op (watchOS has no clipboard API) |
| JVM | ✅ | ✅ | ✅ | ✅ | Uses AWT Toolkit |
| JavaScript | ✅ | ❌ | ❌ | ❌ | Async API, write-only for sync |
| Wasm JS | ⚠️ | ⚠️ | ⚠️ | ⚠️ | No-op (complex JS interop required) |
| Linux | ✅ | ✅ | ✅ | ✅ | Requires xclip or xsel |
| Windows | ✅ | ✅ | ✅ | ✅ | Uses Win32 API |
| WASI | ❌ | ❌ | ❌ | ❌ | No clipboard in WASI runtime |

**Legend:**
- ✅ Full support
- ⚠️ No-op (always returns false/null, no error)
- ❌ Not supported

## Platform-Specific Notes

### Android

The library uses a `ContentProvider` to automatically obtain the application context when the app starts. This is the same pattern used by Firebase, WorkManager, and other Android libraries. **No initialization code needed.**

```kotlin
// Just works - no setup needed!
copyToClipboard("Hello from Android!")
```

### iOS / macOS

Uses platform-native pasteboard APIs (`UIPasteboard` on iOS, `NSPasteboard` on macOS) for full clipboard support.

### tvOS / watchOS

These platforms don't have a user-accessible clipboard API. All clipboard functions are no-ops:
- `copyToClipboard()` returns `false`
- `getFromClipboard()` returns `null`
- `hasClipboardText()` returns `false`
- `clearClipboard()` does nothing

### JavaScript (Browser)

Due to browser security restrictions, the Clipboard API is asynchronous and requires user interaction. The synchronous `copyToClipboard()` function initiates the copy but cannot guarantee completion.

**Limitations:**
- `getFromClipboard()` always returns `null` (async read not supported in sync API)
- `hasClipboardText()` always returns `false`

For full async support, consider using the browser's native Clipboard API directly in JS-specific code.

### Linux

Requires `xclip` or `xsel` to be installed:

```bash
# Ubuntu/Debian
sudo apt-get install xclip

# Fedora
sudo dnf install xclip

# Arch
sudo pacman -S xclip
```

### Windows

Uses native Win32 API (`OpenClipboard`, `SetClipboardData`, `GetClipboardData`). Works out of the box.

## Error Handling

All functions are designed to fail gracefully:

```kotlin
// copyToClipboard returns false on failure
if (!copyToClipboard(text)) {
    // Handle failure (show error, log, etc.)
    showError("Failed to copy to clipboard")
}

// getFromClipboard returns null on failure or empty clipboard
val content = getFromClipboard() ?: "No content"

// hasClipboardText returns false on unsupported platforms
val canPaste = hasClipboardText()
```

## Thread Safety

- **Android**: Uses the main thread implicitly (ClipboardManager requirement)
- **iOS/macOS**: Thread-safe (pasteboard APIs handle synchronization)
- **JVM**: Thread-safe (AWT handles synchronization)
- **Native platforms**: Not thread-safe (use from main thread)

## See Also

- [Home](Home) - Main documentation
- [Adding New Features](Adding-New-Features) - Contributing guide
- [GitHub Issues](https://github.com/MobileByteLabs/KmpToolkit/issues) - Report bugs or request features
