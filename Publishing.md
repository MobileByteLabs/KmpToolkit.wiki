# Publishing

Guide for publishing KMP Toolkit to Maven Central.

## Prerequisites

### 1. Sonatype Central Portal Account

1. Create an account at [central.sonatype.com](https://central.sonatype.com/)
2. Verify your namespace (`io.github.mobilebytelabs`)

### 2. GPG Key for Signing

Generate a GPG key:

```bash
gpg --full-generate-key
```

Export the key:

```bash
# Get key ID (last 8 characters of the long ID)
gpg --list-secret-keys --keyid-format LONG

# Export as base64
gpg --armor --export-secret-keys YOUR_KEY_ID | base64 > gpg-key.txt
```

### 3. GitHub Secrets

Configure these secrets at the **organization level** (Settings → Secrets → Actions):

| Secret | Description |
|--------|-------------|
| `MAVEN_CENTRAL_USERNAME` | Central Portal **user token name** (not your email) |
| `MAVEN_CENTRAL_PASSWORD` | Central Portal **user token password** (not your password) |
| `SIGNING_KEY_ID` | GPG key ID (last 8 characters) |
| `SIGNING_PASSWORD` | GPG key passphrase |
| `GPG_KEY_CONTENTS` | Base64-encoded GPG private key |

#### Generating User Tokens

1. Go to [central.sonatype.com](https://central.sonatype.com/)
2. Click your username → **Account Settings**
3. Click **Generate User Token**
4. Copy the generated `tokenName` and `tokenPassword`

> **Important**: User tokens are different from your login credentials. The publish workflow uses these tokens for authentication.

## Release Process

### 1. Update Version

Edit `cmp-library/build.gradle.kts`:

```kotlin
version = "0.3.0"  // New version
```

### 2. Commit & Push

```bash
git add cmp-library/build.gradle.kts
git commit -m "chore: bump version to 0.3.0"
git push origin development
```

### 3. Create GitHub Release

1. Go to [Releases](https://github.com/MobileByteLabs/KmpToolkit/releases)
2. Click **Draft a new release**
3. Create a new tag (e.g., `v0.3.0`)
4. Add release title and notes
5. Click **Publish release**

The publish workflow will automatically:
- Run all tests
- Build all platform artifacts
- Sign with GPG
- Publish to Maven Central

### 4. Verify Publication

After the workflow completes:

1. Check [Maven Central](https://central.sonatype.com/artifact/io.github.mobilebytelabs/kmp-toolkit) for the new version
2. Wait ~30 minutes for sync to complete

## Manual Publishing

For manual publishing or debugging:

```bash
# Set environment variables
export ORG_GRADLE_PROJECT_mavenCentralUsername=<token-name>
export ORG_GRADLE_PROJECT_mavenCentralPassword=<token-password>
export ORG_GRADLE_PROJECT_signingInMemoryKeyId=<key-id>
export ORG_GRADLE_PROJECT_signingInMemoryKeyPassword=<passphrase>
export ORG_GRADLE_PROJECT_signingInMemoryKey=$(cat /path/to/key.asc)

# Publish
./gradlew :cmp-library:publishAllPublicationsToMavenCentralRepository
```

## Workflow Dispatch

You can also trigger publishing manually:

1. Go to [Actions → Publish](https://github.com/MobileByteLabs/KmpToolkit/actions/workflows/publish.yml)
2. Click **Run workflow**
3. Enter the version (e.g., `0.3.0`)
4. Click **Run workflow**

## Troubleshooting

### 401 Unauthorized

- Verify secrets are set at organization level
- Ensure using **user tokens**, not login credentials
- Check token hasn't expired

### Signing Failed

- Verify GPG key is base64 encoded
- Check `SIGNING_KEY_ID` is last 8 characters
- Ensure passphrase is correct

### Publication Not Appearing

- Maven Central sync can take 30+ minutes
- Check [Central Portal](https://central.sonatype.com/) for deployment status

## See Also

- [Development Guide](Development-Guide) - Setup instructions
- [Architecture](Architecture) - Project structure
- [Adding New Features](Adding-New-Features) - Contributing guide
