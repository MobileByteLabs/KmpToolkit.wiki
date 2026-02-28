# Development Guide

This guide covers setting up your development environment and working with the KMP Toolkit codebase.

## Prerequisites

- **JDK 21** or higher
- **Android SDK** (for Android development)
- **Xcode 15+** (for iOS development, macOS only)

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/MobileByteLabs/KmpToolkit.git
cd KmpToolkit
```

### 2. Set Up Git Hooks

```bash
bash scripts/setup-hooks.sh
```

### 3. Build the Project

```bash
./gradlew build
```

## Running Tests

```bash
# All platforms
./gradlew allTests

# Specific platforms
./gradlew jvmTest
./gradlew iosSimulatorArm64Test
./gradlew macosArm64Test
./gradlew linuxX64Test
```

## Code Quality

### Formatting

```bash
# Check formatting
./gradlew spotlessCheck

# Apply formatting
./gradlew spotlessApply
```

### Static Analysis

```bash
# Run Detekt
./gradlew detekt
```

### Full Check

```bash
# Run all checks (formatting + analysis + tests)
./gradlew check
```

## Sample App

A Compose Multiplatform sample app is included to test the library:

### Desktop (macOS, Windows, Linux)

```bash
./gradlew :sample-app:run
```

### Android

```bash
./gradlew :sample-app:installDebug
```

### iOS

Open `sample-app/iosApp/iosApp.xcodeproj` in Xcode, or use the KMM plugin in Android Studio.

### Web (WebAssembly)

```bash
./gradlew :sample-app:wasmJsBrowserRun
```

## IDE Setup

### Android Studio / IntelliJ IDEA

1. Open the project root directory
2. Wait for Gradle sync to complete
3. Install the Kotlin Multiplatform plugin if prompted

### Xcode (iOS development)

1. Open `sample-app/iosApp/iosApp.xcodeproj`
2. Select your target device/simulator
3. Build and run

## Common Tasks

### Adding a New Platform Implementation

1. Create the source set directory: `cmp-library/src/{platform}Main/kotlin/...`
2. Implement the `actual` functions
3. Add tests if the platform supports them
4. Update documentation

### Debugging Native Platforms

For iOS/macOS debugging, use Xcode's debugger. For Linux/Windows, use platform-specific tools or logging.

## Troubleshooting

### Gradle Sync Issues

```bash
./gradlew clean
./gradlew --refresh-dependencies
```

### Kotlin/Native Cache Issues

```bash
rm -rf ~/.konan
./gradlew build
```

### iOS Simulator Not Found

Ensure Xcode command-line tools are installed:

```bash
xcode-select --install
```

## See Also

- [Architecture](Architecture) - Project structure
- [Publishing](Publishing) - Release process
- [Adding New Features](Adding-New-Features) - Contributing guide
