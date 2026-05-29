# Platform Matrix

Per-module × per-platform support across all toolkit modules. Authoritative source for IPC suite cells: [`docs/inter-app-comms/CAPABILITY_MATRIX.md`](https://github.com/MobileByteLabs/KmpToolkit/blob/development/docs/inter-app-comms/CAPABILITY_MATRIX.md).

**Legend:** ✅ Real native impl · ⚠️ Limited / fallback · ❌ UnsupportedPlatform (architectural) · — Target not declared

## Core utilities

| Module | Android | iOS | macOS | JVM | JS | wasmJs | Linux | mingw | tvOS | watchOS |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| [[Clipboard]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| [[Bubble]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — |
| [[Toast]] | ✅ | ✅ | ✅ | ✅ | — | — | — | — | — | — |
| [[Open URL\|Open-URL]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| [[Deep Link\|Deep-Link]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| [[App Update]] | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ | — | — |
| [[Remote Config\|Remote-Config]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| [[Product Tickets\|Product-Tickets]] | ✅ | ✅ | ✅ | ✅ | — | — | — | — | — | — |
| [[PDF Generator\|PDF-Generator]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| [[Firebase Analytics\|Firebase-Analytics]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — |

## Networking

| Module | Android | iOS | macOS | JVM | JS | wasmJs | Linux | mingw | tvOS | watchOS | WasmWASI |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| [[Network Monitor\|Network-Monitor]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [[Network Monitor Compose\|Network-Monitor-Compose]] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — | — |

## Inter-app comms (v0.4)

### cmp-share

| Target | Text | Url | Image | File | Multi |
|---|:--:|:--:|:--:|:--:|:--:|
| Android | ✅ | ✅ | ✅ | ✅ | ✅ |
| iOS | ✅ | ✅ | ✅ | ✅ | ✅ |
| macOS | ✅ | ✅ | ✅ | ✅ | ✅ |
| JVM | ⚠️ AWT clip | ✅ shell | ⚠️ clip | ⚠️ FileDialog | ⚠️ |
| JS / wasmJs | ✅ navigator.share | ✅ | ✅ | ✅ | ✅ |
| Linux | ✅ xclip | ✅ xdg-open | ⚠️ deferred | ✅ | ✅ |
| mingw | ✅ clip.exe | ✅ cmd start | ❌ ADR-09 #3 | ❌ | ❌ |
| tvOS / watchOS | ✅ WCSession (watchOS) / ❌ tvOS | ✅ / ❌ | ❌ ADR-09 #1/#2 | ❌ | ❌ |

### cmp-intent-launcher

| Target | PickImage | PickDocument | PickContact | Arbitrary URL | SystemIntents.openAppSettings | SystemIntents.createDocument |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Android | ✅ | ✅ | ✅ | ✅ ACTION_VIEW | ✅ APPLICATION_DETAILS | ✅ Proxy Activity + SAF |
| iOS | ✅ PHPicker | ✅ UIDocumentPicker | ✅ CNContactPicker | ✅ UIApplication.openURL | ✅ openSettingsURLString | ✅ DocumentPicker(Export) |
| macOS | ✅ NSOpenPanel | ✅ NSOpenPanel | ❌ #4 | ✅ NSWorkspace | ✅ x-apple.systempreferences | ✅ NSSavePanel |
| JVM Desktop | ✅ AWT FileDialog | ✅ AWT FileDialog | ❌ #7 | ⚠️ Desktop.browse | ✅ OS-aware shell | ✅ JFileChooser (headless-safe) |
| JS / wasmJs | ✅ `<input>` | ✅ `<input>` | ❌ no API | ⚠️ window.open | ❌ #15 | ✅ showSaveFilePicker (Chromium) |
| Linux | ✅ zenity | ✅ zenity | ❌ #7 | ✅ xdg-open | ✅ shell chain | ✅ zenity --save |
| mingw | ❌ #8 | ❌ #8 | ❌ #8 | ✅ cmd start | ✅ start ms-settings: | ❌ #13 |
| tvOS / watchOS | ❌ #5/#6 | ❌ #5/#6 | ❌ #5/#6 | ❌ / ✅ WKExtension | ❌ #14 | ❌ #14 |

### cmp-app-intents

| Target | `register()` | Runtime registry | OS surface |
|---|:--:|:--:|---|
| Android | ✅ | ✅ in-memory | ✅ shortcuts.xml capability tags via `generateShortcutsXml` |
| iOS / macOS | ✅ | ✅ | ✅ Swift bridge + AppShortcutsProvider |
| tvOS / watchOS | ✅ | ✅ | ✅ manifest + Swift bridge (limited) |
| Linux | ✅ | ✅ | ✅ XDG `.desktop` action handlers |
| mingw | ✅ | ✅ | ⚠️ APPDATA manifest (IShellLinkW deferred) |
| JVM Desktop | ⚠️ no-op | ✅ in-memory | ❌ #9 no canonical surface |
| JS / wasmJs | ⚠️ no-op | ✅ in-memory | ❌ #10 PWA shortcuts = future module |

## ADR-09 quick reference

Architectural deferrals (`❌` cells with `#N` annotation above):

| # | Module | Reason |
|---|---|---|
| #1 | cmp-share | tvOS lacks UIPasteboard / native share surface |
| #2 | cmp-share | watchOS binary handoff bit-width conflict on watchosArm32 |
| #3 | cmp-share | Win32 CF_DIB binary clipboard cinterop on macOS host |
| #4 | cmp-intent-launcher | macOS NSOpenPanel contact picker doesn't exist |
| #5 | cmp-intent-launcher | tvOS lacks PHPicker / UIDocumentPicker / CNContactPicker |
| #6 | cmp-intent-launcher | watchOS lacks all picker surfaces |
| #7 | cmp-intent-launcher | Linux / JVM lack canonical contact picker API |
| #8 | cmp-intent-launcher | mingw `GetOpenFileNameW` Win32 cinterop on macOS host |
| #9 | cmp-app-intents | JVM Desktop has no canonical OS-level intent / App Actions API |
| #10 | cmp-app-intents | Web has no canonical OS-level intent API (PWA shortcuts ≠ App Intents) |
| #11 | cmp-app-intents | tier-3 (tvOS/watchOS/Linux/mingw) Swift bridge handoff deferred |
| #12 | cmp-app-intents | Gradle codegen ships in v0.4 |
| #13 | cmp-intent-launcher | mingw `GetSaveFileNameW` Win32 cinterop on macOS host |
| #14 | cmp-intent-launcher | tvOS / watchOS — no Settings deep-link, no document picker |
| #15 | cmp-intent-launcher | JS / wasmJs — browsers have no app-scoped settings surface |

Full audit: [ADR-09](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-app-intents/adrs/ADR-09-platform-impl-exits.md).
