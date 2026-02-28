# Adding New Features

This guide explains how to add new utility features to KMP Toolkit and properly document them.

## Overview

When adding a new feature to KMP Toolkit, you must:

1. Implement the feature with platform-specific code
2. Write tests
3. Update the GitHub Wiki documentation
4. Update the README
5. Create a release

## Step 1: Implement the Feature

### Directory Structure

Create your feature in `cmp-library/src/`:

```
cmp-library/src/
├── commonMain/kotlin/com/mobilebytelabs/kmptoolkit/{feature}/
│   └── {Feature}.kt              # expect declarations
├── androidMain/kotlin/com/mobilebytelabs/kmptoolkit/{feature}/
│   └── {Feature}.android.kt      # Android implementation
├── iosMain/kotlin/com/mobilebytelabs/kmptoolkit/{feature}/
│   └── {Feature}.ios.kt          # iOS implementation
├── jvmMain/kotlin/com/mobilebytelabs/kmptoolkit/{feature}/
│   └── {Feature}.jvm.kt          # JVM implementation
├── ... (other platforms)
└── commonTest/kotlin/com/mobilebytelabs/kmptoolkit/{feature}/
    └── {Feature}Test.kt          # Common tests
```

### Common API (expect/actual pattern)

In `commonMain`, define the public API:

```kotlin
// commonMain/.../MyFeature.kt
package com.mobilebytelabs.kmptoolkit.myfeature

/**
 * Brief description of the function.
 *
 * @param param Description of parameter
 * @return Description of return value
 * @since x.x.x
 */
expect fun myFunction(param: String): Boolean
```

### Platform Implementations

Implement `actual` functions for each platform:

```kotlin
// androidMain/.../MyFeature.android.kt
actual fun myFunction(param: String): Boolean {
    // Android-specific implementation
}

// iosMain/.../MyFeature.ios.kt
actual fun myFunction(param: String): Boolean {
    // iOS-specific implementation
}
```

### Unsupported Platforms

For platforms where the feature isn't available, provide no-op implementations:

```kotlin
// wasmJsMain/.../MyFeature.wasmJs.kt
actual fun myFunction(param: String): Boolean = false
```

## Step 2: Write Tests

Create tests in `commonTest`:

```kotlin
// commonTest/.../MyFeatureTest.kt
class MyFeatureTest {
    @Test
    fun testBasicUsage() {
        val result = myFunction("test")
        assertTrue(result, "Expected true result")
    }
}
```

Run tests:

```bash
./gradlew :cmp-library:allTests
```

## Step 3: Update GitHub Wiki

### Create Feature Page

Create a new wiki page `{Feature}.md`:

```markdown
# {Feature Name}

Brief description of the feature.

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/kmp-toolkit)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit)

## Installation

```kotlin
commonMain.dependencies {
    implementation("io.github.mobilebytelabs:kmp-toolkit:<version>")
}
```

> Replace `<version>` with the latest version from [Maven Central](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit).

## API Reference

| Function | Description | Returns |
|----------|-------------|---------|
| `functionName(params)` | What it does | Return type |

## Usage Examples

### Basic Usage

```kotlin
// Example code
```

## Platform Support

| Platform | Supported | Notes |
|----------|:---------:|-------|
| Android | ✅ | |
| iOS | ✅ | |
| ... | | |

## See Also

- [Home](Home)
- [Other Feature](Other-Feature)
```

### Update Home Page

Add your feature to the Features table in `Home.md`:

```markdown
## Features

| Feature | Description | Platforms |
|---------|-------------|-----------|
| [Clipboard](Clipboard) | Copy, paste, check & clear clipboard | All platforms |
| [YourFeature](YourFeature) | Your feature description | Platforms |
```

### Wiki Update Commands

```bash
# Clone wiki repo
git clone https://github.com/MobileByteLabs/KmpToolkit.wiki.git

# Add/edit pages
cd KmpToolkit.wiki
# ... edit files ...

# Commit and push
git add .
git commit -m "docs: add {Feature} documentation"
git push
```

## Step 4: Update README

Update `README.md` in the main repository:

### Add Feature to Features Section

```markdown
## Features

### Clipboard
Cross-platform clipboard operations with zero configuration.
[See Wiki for details](https://github.com/MobileByteLabs/KmpToolkit/wiki/Clipboard)

### YourFeature
Your feature description.
[See Wiki for details](https://github.com/MobileByteLabs/KmpToolkit/wiki/YourFeature)
```

### Add Platform Support Table (if different from others)

### Add Quick Start Example

```markdown
## Quick Start

### YourFeature

```kotlin
import com.mobilebytelabs.kmptoolkit.yourfeature.yourFunction

yourFunction("example")
```

## Step 5: Create Release

1. Update version in `cmp-library/build.gradle.kts`
2. Commit all changes
3. Create a GitHub release with appropriate tag (e.g., `v0.3.0`)
4. The publish workflow will automatically deploy to Maven Central

## Checklist

Before submitting your PR, verify:

- [ ] All platform implementations are complete (or no-op where unsupported)
- [ ] Tests pass on all platforms: `./gradlew :cmp-library:allTests`
- [ ] Code is formatted: `./gradlew spotlessApply`
- [ ] No detekt issues: `./gradlew detekt`
- [ ] Wiki page created with:
  - [ ] Maven badge (no hardcoded version)
  - [ ] Installation instructions
  - [ ] API reference table
  - [ ] Usage examples
  - [ ] Platform support table
- [ ] Home.md updated with feature link
- [ ] README.md updated with feature section
- [ ] Version bumped in build.gradle.kts

## Documentation Standards

### Version References

**Never hardcode versions.** Always use:

1. Maven badge: `[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/kmp-toolkit)](...)`
2. Placeholder: `<version>` with link to Maven Central
3. Reference text: "See the badge above for the latest version"

### Platform Support Tables

Use consistent symbols:
- ✅ Full support
- ⚠️ Partial/No-op (fails gracefully)
- ❌ Not supported (may throw error)

### Code Examples

- Keep examples concise and focused
- Show import statements
- Include error handling where relevant
- Add comments for clarity

## Questions?

- [Open an Issue](https://github.com/MobileByteLabs/KmpToolkit/issues)
- [Contributing Guide](https://github.com/MobileByteLabs/KmpToolkit/blob/development/CONTRIBUTING.md)
