# Architecture

Overview of the KMP Toolkit project structure and design.

## Project Structure

```
KmpToolkit/
├── cmp-library/                    # Main library module
│   ├── build.gradle.kts            # Library build config & publishing
│   └── src/
│       ├── commonMain/             # Shared code (all platforms)
│       ├── commonTest/             # Shared tests
│       │
│       ├── androidMain/            # Android implementation
│       ├── jvmMain/                # JVM/Desktop implementation
│       │
│       ├── appleMain/              # Shared Apple code
│       ├── iosMain/                # iOS-specific
│       ├── macosMain/              # macOS-specific
│       ├── tvosMain/               # tvOS-specific
│       ├── watchosMain/            # watchOS-specific
│       │
│       ├── linuxMain/              # Linux (x64, arm64)
│       ├── mingwMain/              # Windows (mingwX64)
│       │
│       ├── jsMain/                 # JavaScript (Browser, Node.js)
│       ├── wasmJsMain/             # WebAssembly JS
│       └── wasmWasiMain/           # WebAssembly WASI
│
├── sample-app/                     # Demo app (Compose Multiplatform)
│   ├── build.gradle.kts
│   └── src/
│       ├── commonMain/             # Shared UI
│       ├── androidMain/            # Android entry point
│       ├── desktopMain/            # Desktop entry point
│       ├── iosMain/                # iOS entry point
│       └── wasmJsMain/             # Web entry point
│
├── config/
│   └── detekt/                     # Static analysis config
│       ├── detekt.yml
│       └── baseline.xml
│
├── scripts/
│   ├── setup-hooks.sh              # Git hooks installer
│   ├── pre-commit.sh               # Pre-commit hook
│   └── pre-push.sh                 # Pre-push hook
│
├── .github/
│   ├── workflows/
│   │   ├── gradle.yml              # CI workflow
│   │   └── publish.yml             # Maven Central publish
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── build.gradle.kts                # Root build config
├── settings.gradle.kts             # Project settings
└── gradle/
    └── libs.versions.toml          # Version catalog
```

## Source Set Hierarchy

KMP Toolkit uses Kotlin's default hierarchy template:

```
                    commonMain
                        │
         ┌──────────────┼──────────────┐
         │              │              │
      jvmMain       nativeMain       jsMain
         │              │              │
         │    ┌─────────┴─────────┐    │
         │    │                   │    │
         │  appleMain         linuxMain
         │    │                   │
         │  ┌─┴───┬───┬───┐       │
         │  │     │   │   │       │
         │ iosMain macosMain    mingwMain
         │        tvosMain
         │        watchosMain
         │
    androidMain
```

## Design Principles

### 1. Zero Configuration

Users should be able to use features immediately without any setup code.

**Android Example**: Uses `ContentProvider` for auto-initialization (like Firebase).

```kotlin
// Just works - no init needed
copyToClipboard("Hello!")
```

### 2. Expect/Actual Pattern

Common API defined in `commonMain`, platform implementations in respective source sets.

```kotlin
// commonMain
expect fun copyToClipboard(text: String): Boolean

// androidMain
actual fun copyToClipboard(text: String): Boolean {
    // Android ClipboardManager implementation
}

// iosMain
actual fun copyToClipboard(text: String): Boolean {
    // UIPasteboard implementation
}
```

### 3. Graceful Degradation

Features fail gracefully on unsupported platforms (return `false`/`null` instead of throwing).

```kotlin
// tvosMain - no clipboard API available
actual fun copyToClipboard(text: String): Boolean = false
actual fun getFromClipboard(): String? = null
```

### 4. Minimal Dependencies

The library has zero external dependencies beyond the Kotlin standard library.

## Module Dependencies

```
sample-app ──depends──▶ cmp-library
```

## Build Configuration

### Version Catalog (`gradle/libs.versions.toml`)

```toml
[versions]
kotlin = "2.2.20"
agp = "8.9.0"
compose-multiplatform = "1.10.1"
vanniktechMavenPublish = "0.36.0"

[plugins]
kotlinMultiplatform = { id = "org.jetbrains.kotlin.multiplatform", version.ref = "kotlin" }
```

### Publishing (`cmp-library/build.gradle.kts`)

Uses [vanniktech-maven-publish](https://github.com/vanniktech/gradle-maven-publish-plugin) for Maven Central.

## Testing Strategy

- **commonTest**: Shared tests run on all platforms
- **Platform-specific tests**: When behavior differs by platform
- **CI Matrix**: Tests on JVM, macOS, iOS Simulator

## See Also

- [Development Guide](Development-Guide) - Setup instructions
- [Publishing](Publishing) - Release process
- [Adding New Features](Adding-New-Features) - Contributing guide
