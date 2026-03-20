# Blink Shell Architecture Overview

Blink Shell is a professional-grade terminal emulator for iOS, combining SSH and Mosh connectivity with Chromium's hterm.js for rendering. It ships as a native iOS app written in Swift and Objective-C, with a WebKit-based terminal display powered by JavaScript.

**Current version**: v18.3.0 | **License**: GPL v3 | **Platforms**: iOS 16.1+ (iPhone & iPad)

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Directory Structure](#directory-structure)
3. [Languages and Dependencies](#languages-and-dependencies)
4. [Terminal Rendering: hterm.js Integration](#terminal-rendering-htermjs-integration)
5. [Session Management](#session-management)
6. [Multi-Terminal and Multi-Window](#multi-terminal-and-multi-window)
7. [Input Pipeline](#input-pipeline)
8. [SSH and Mosh Connectivity](#ssh-and-mosh-connectivity)
9. [File Management](#file-management)
10. [Configuration and Settings](#configuration-and-settings)
11. [Build and Development](#build-and-development)
12. [Key Design Patterns](#key-design-patterns)

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    iOS Application                        │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │ SpaceController (UIPageViewController wrapper)    │    │
│  │  ┌────────┐  ┌────────┐  ┌────────┐             │    │
│  │  │TermCtrl│  │TermCtrl│  │TermCtrl│  ← swipeable│    │
│  │  └───┬────┘  └────────┘  └────────┘    tabs      │    │
│  └──────┼───────────────────────────────────────────┘    │
│         │                                                │
│  ┌──────▼──────────────────────────────────────────┐     │
│  │ TermView (WKWebView)                            │     │
│  │  ┌────────────────────────────────────────┐     │     │
│  │  │ hterm.js + term.js + patches           │     │     │
│  │  │ (Chromium terminal emulator in WebKit) │     │     │
│  │  └────────────────────────────────────────┘     │     │
│  └──────┬──────────────────────────────────────────┘     │
│         │ JS ←→ Native bridge                            │
│  ┌──────▼──────────────────────────────────────────┐     │
│  │ TermDevice (PTY emulation via pipes)            │     │
│  └──────┬──────────────────────────────────────────┘     │
│         │                                                │
│  ┌──────▼──────────────────────────────────────────┐     │
│  │ MCPSession → SSHSession / MoshSession           │     │
│  │ (libssh2, libmosh, ios_system)                  │     │
│  └─────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────┘
```

The app has four main layers:

1. **UI Layer** — `SpaceController` manages multiple terminal tabs; each tab is a `TermController`
2. **Rendering Layer** — `TermView` wraps a `WKWebView` running hterm.js for VT100/xterm display
3. **Device Layer** — `TermDevice` emulates a PTY using Unix pipes (iOS forbids real PTY creation)
4. **Session Layer** — `MCPSession` runs shell commands, SSH, or Mosh connections in background threads

---

## Directory Structure

```
blink/
├── Blink/                      # Main iOS app source
│   ├── Commands/               # Built-in shell commands (ssh, mosh, config, etc.)
│   ├── SmarterKeys/            # Custom keyboard input system
│   ├── WebKit/                 # WebKit/terminal integration
│   ├── Snippets/               # Code snippets feature
│   ├── Subscriptions/          # In-app purchase handling
│   └── ...
├── BlinkCode/                  # Remote code editing features (WebSocket server)
├── BlinkConfig/                # Host, key, and SSH configuration models
├── BlinkFiles/                 # File operations abstraction layer
├── BlinkFileProvider/          # iOS File Provider extension (SSH filesystems)
├── BlinkSnippets/              # Snippet storage (local, GitHub, iCloud)
├── SSH/                        # Pure Swift SSH client (wraps libssh2)
├── Sessions/                   # Session types: MCPSession, SSHSession, MoshSession
├── Settings/                   # Settings UI and preference models
│   ├── Model/                  # BLKDefaults, BKFont, BKTheme, BKResource
│   └── ViewControllers/        # Settings screens (SwiftUI + UIKit)
├── Resources/                  # Web assets, fonts, themes
│   ├── hterm_all.min.js        # Chromium hterm (minified)
│   ├── hterm_all.patches.js    # Blink's hterm patches
│   ├── term.html               # Terminal HTML shell
│   ├── term.js                 # JS bridge between hterm and native
│   ├── term.css                # Font-face declarations
│   └── blink-uio.min.js       # Smart keyboard JS layer
├── Frameworks/                 # Git submodules (ios_system, MBProgressHUD)
├── AppDelegate.m               # App lifecycle
├── SceneDelegate.swift         # Multi-window scene management
└── main.m                      # Entry point
```

### Key Files Quick Reference

| What | Where |
|------|-------|
| Terminal rendering bridge | `Resources/term.js` |
| hterm patches | `Resources/hterm_all.patches.js` |
| Terminal HTML host | `Resources/term.html` |
| Terminal native wrapper | `Blink/TermView.m` |
| Terminal controller | `Blink/TermController.swift` |
| Tab/space management | `Blink/SpaceController.swift` |
| PTY device emulation | `Blink/TermDevice.m` |
| Session base class | `Sessions/MCPSession.m` |
| SSH session | `Sessions/SSHSession.m` |
| Mosh session | `Sessions/MoshSession.m` |
| Session registry | `Blink/SessionRegistry.swift` |
| SSH client library | `SSH/SSHClient.swift` |
| Smart keyboard (native) | `Blink/SmarterKeys/SmarterTermInput.swift` |
| Smart keyboard (JS) | `Resources/blink-uio.min.js` |
| Keyboard native bridge | `Blink/SmarterKeys/KBWebViewBase.m` |
| Host configuration | `BlinkConfig/BKHosts.swift` |
| Theme management | `Settings/Model/BKTheme.m` |
| Font management | `Settings/Model/BKFont.m` |

---

## Languages and Dependencies

**Languages**: Swift (primary, ~249 files), Objective-C (system integration, ~69 .m files), JavaScript (terminal rendering), C/C++ (low-level integration)

**Key Dependencies**:

| Dependency | Purpose | Integration |
|------------|---------|-------------|
| hterm.js | Terminal emulation (Chromium) | Bundled minified JS in Resources/ |
| libssh2 | SSH protocol | Precompiled framework |
| libmosh | Mosh mobile shell | Precompiled framework |
| ios_system | Unix command emulation on iOS | Git submodule |
| WebKit | Hosts hterm in WKWebView | System framework |
| Combine | Reactive async patterns | System framework |
| Network.framework | Low-level networking (NWConnection) | System framework |
| RevenueCat | Subscription management | Swift Package |

---

## Terminal Rendering: hterm.js Integration

This is the most architecturally distinctive part of Blink. Rather than implementing a terminal emulator natively, Blink runs Chromium's hterm.js inside a WKWebView. This gives high-fidelity VT100/xterm rendering with Unicode, color, and font support "for free."

### Loading Sequence

`term.html` loads scripts in this order:

1. **webfontloader.js** — async custom font loading
2. **base64js.min.js** — binary data encoding
3. **hterm_all.min.js** — the full Chromium hterm library (~407KB minified)
4. **hterm_all.patches.js** — Blink-specific patches to hterm behavior
5. **term.js** — the bridge layer connecting hterm to native iOS code

### Initialization Flow

```
Native: TermView loads term.html in WKWebView
  → JS: hterm_all.min.js loaded (Chromium terminal emulator)
  → JS: hterm_all.patches.js applies Blink-specific patches
  → JS: term.js runs term_init()
    → Sets up hterm preferences (in-memory storage, raw UTF-8, etc.)
    → Applies user theme/font settings
    → Waits for WebFont.load() to complete
    → Calls term_setup() which creates hterm.Terminal instance
    → hterm decorates the #terminal div
    → On ready: posts "terminalReady" to native with terminal size and background color
  → Native: TermView receives "terminalReady", syncs background color, starts session
```

### Output Data Flow (Session → Screen)

```
MCPSession (background thread, running SSH/Mosh/shell)
  → writes to TermDevice output pipe (fd)
  → ViewStream reads pipe via dispatch_io
  → TermDevice checks UTF-8 completeness at buffer boundaries
    → Complete UTF-8: calls TermView.write(string)
    → Incomplete UTF-8: saves remainder, sends complete portion;
      or falls back to base64 encoding
  → TermView calls evaluateJavaScript("term_write(data)") or term_write_b64()
  → term.js: t.interpret(data) — hterm's VT escape sequence interpreter
  → hterm renders to DOM (x-row/x-col span elements)
```

The UTF-8 boundary handling in `TermDevice.m` is notable: since data arrives in arbitrary-sized chunks, a multi-byte UTF-8 character can be split across two reads. The function `__sizeOfIncompleteSequenceAtTheEnd()` detects this and defers the incomplete bytes to the next read.

### Input Data Flow (Keyboard → Session)

```
User types on hardware/soft keyboard
  → blink-uio.min.js captures keystrokes, maps to terminal escape sequences
  → Posts to window.webkit.messageHandlers._kb with operation "out"
  → KBWebViewBase.m receives message, calls onOut(data)
  → SmarterTermInput.onOut() → TermDevice.write(input)
  → Writes to TermDevice input pipe
  → MCPSession reads from stdin pipe
```

### JavaScript ↔ Native Bridge

Two WKWebView message handlers form the bridge:

**`interOp`** (terminal operations, handled by `TermView.m`):
- Native → JS: `evaluateJavaScript()` calls like `term_write()`, `term_setFontFamily()`, `term_applySexyTheme()`
- JS → Native: `window.webkit.messageHandlers.interOp.postMessage({op, data})`
- Key operations: `terminalReady`, `sigwinch` (resize), `copy`, `sendString`, `ring-bell`, `notify`, `api`

**`_kb`** (keyboard operations, handled by `KBWebViewBase.m`):
- JS → Native: `window.webkit.messageHandlers._kb.postMessage({op, data})`
- Key operations: `out` (input), `mods` (modifier keys), `ime` (input method), `selection`, `command`

### hterm Patches

`hterm_all.patches.js` applies four targeted modifications:

1. **Focus event reporting** — Sends `ESC[I` / `ESC[O` escape sequences when terminal gains/loses focus (enables shell prompts that react to focus)
2. **Cursor visibility** — Fixes cursor blink state management for iOS lifecycle
3. **Mouse mode remapping** — Converts DEC mode 1003 (all mouse movement) to 1002 (button events only), since hterm lacks full movement tracking
4. **Overlay suppression** — Disables hterm's built-in resize overlay (native HUD used instead)

### Theme and Font Application

- **Themes**: Applied via `term_applySexyTheme(theme)` which sets hterm preferences for `color-palette-overrides`, `foreground-color`, and `background-color`. Can be changed at runtime without reload.
- **Fonts**: Loaded via WebFont.load(), declared as @font-face in `term.css`. Includes Powerline/Nerd Font variants. Font size detection uses canvas measurement by default.
- **Pinch-to-zoom**: `term_scale(factor)` applies CSS transform scaling (0.3x to 3.0x range)

---

## Session Management

### SessionRegistry

`SessionRegistry` (`Blink/SessionRegistry.swift`) is the singleton that tracks all terminal sessions:

```swift
class SessionRegistry {
    private var _sessionsIndex: [UUID: SuspendableSession]  // Active sessions
    private var _metaIndex: [UUID: SessionMeta]             // Metadata for all sessions
}
```

Sessions are stored on disk at `~/Library/ApplicationSupport/sessions/` with a JSON index file and per-session archived data.

### Session Hierarchy

```
Session (ObjC base class)
  └── MCPSession (shell environment, command execution)
        ├── Spawns SSHSession (via ssh command)
        ├── Spawns MoshSession (via mosh command)
        └── Runs built-in commands via ios_system()
```

- **Session.m** — Abstract base. Creates background pthreads for execution. Provides `executeWithArgs:`, `kill`, `suspend`, `sigwinch`.
- **MCPSession.m** — The interactive shell. Shows `blink>` prompt, dispatches commands, manages child processes. Uses `ios_system()` for Unix command emulation.
- **SSHSession.m** — Wraps the Swift SSH client for interactive SSH connections.
- **MoshSession.m** — Wraps libmosh for Mosh connections with roaming support.

### Suspension and Restoration

iOS can terminate background apps at any time. Blink handles this with a suspension protocol:

1. **Suspend**: `MCPParams` (terminal state: rows, cols, font, theme) are archived via `NSKeyedArchiver` and written to disk
2. **Resume**: On reactivation, archived state is decoded and the session restarts with previous parameters
3. **Mosh advantage**: Mosh sessions survive network changes and app suspension because the Mosh protocol is designed for this — the server maintains state

### TermDevice: PTY Emulation

iOS doesn't allow `forkpty()` or real PTY creation. `TermDevice.m` emulates a PTY using three Unix pipe pairs:

```
_pinput[2]   — stdin:  user input → shell
_poutput[2]  — stdout: shell output → display
_perror[2]   — stderr: shell errors → display
```

`ViewStream` objects use `dispatch_io` to asynchronously read from the output/error pipes and forward data to `TermView` for rendering.

---

## Multi-Terminal and Multi-Window

### Tab System

`SpaceController` (`Blink/SpaceController.swift`) wraps a `UIPageViewController` for horizontal swiping between terminals:

- `_viewportsKeys: [UUID]` — ordered list of terminal tab identifiers
- Each UUID maps to a `TermController` via `SessionRegistry`
- Swipe left/right navigates between tabs
- HUD shows position indicator (e.g., `[2 of 5]`)
- Keyboard shortcuts: Cmd+T (new tab), Cmd+W (close), Cmd+Shift+[ / ] (switch)

### iPad Multi-Window

Via `SceneDelegate.swift` and UIScene API:

- Each UIWindowScene gets its own `SpaceController` with independent terminal tabs
- Terminals can be moved between windows
- External display support via `ShadowWindow` (mirrors terminal to secondary screen using layer manipulation)

---

## Input Pipeline

### Keyboard Architecture

The keyboard system has both native and web components:

- **KBWebViewBase.m** — Native keyboard bridge. Registers the `_kb` message handler, manages modifier key state, handles IME composition, and disables iOS "smart" text features (autocorrect, smart quotes, smart dashes)
- **SmarterTermInput.swift** — Custom WKWebView subclass. Routes keyboard input from JS to `TermDevice.write()`. Manages the accessory keyboard bar (KBView)
- **blink-uio.min.js** — JavaScript keyboard handler. Maps keycodes to terminal escape sequences (arrows, function keys, modifiers). Handles selection-aware mode changes
- **KBView.swift** — On-screen extra key row UI (Ctrl, Alt, Tab, Esc, arrows) shown above the software keyboard

### Gesture Recognition

`WKWebViewGesturesInteraction` converts touch gestures to terminal events:

| Gesture | Action |
|---------|--------|
| 1-finger tap | Mouse click (`term_reportMouseClick`) |
| 1-finger drag | Mouse movement with delta |
| 2-finger tap | New shell action |
| 2-finger pan | Scroll wheel events |
| Pinch | Font size scaling (`term_scale`) |

Coordinates are translated from view pixels to the terminal's character grid.

---

## SSH and Mosh Connectivity

### SSH Client (`SSH/`)

A pure Swift SSH client wrapping libssh2 with Combine-based async patterns:

- **SSHClient.swift** — Connection management, channel multiplexing
- **SSHClientConfig.swift** — Configuration resolution (merges ~/.ssh/config with app settings)
- **AuthMethods.swift** — Password, public key, keyboard-interactive, agent-based authentication
- **SFTP.swift** / **SCP.swift** — File transfer protocols
- **SSHPortForward.swift** — Local and remote port forwarding
- **SOCKS.swift** — SOCKS proxy support
- **Agent.swift** — SSH agent for key management
- **SEKey.swift** — Secure Enclave hardware key storage

Authentication supports: password, SSH keys (RSA, Ed25519, ECDSA), Secure Enclave keys, WebAuthn/FIDO2, and SSH agent forwarding.

### Mosh Integration

Mosh (Mobile Shell) provides stable connections over unreliable networks:

- `MoshSession.m` wraps the libmosh C library
- Mosh maintains server-side terminal state, so the connection survives network changes, IP roaming, and app backgrounding
- Prediction engine shows local echo before server confirms

---

## File Management

### BlinkFiles Module

`BlinkFiles/` provides a file operations abstraction:

- `BlinkFiles.swift` — Protocol for file operations (Translator pattern)
- `LocalFiles.swift` — Local filesystem access
- `CopyFiles.swift` — Cross-system file copying (local ↔ SSH)

### File Provider Extension

`BlinkFileProvider/` implements iOS's File Provider API, exposing remote SSH filesystems to other iOS apps:

- `FileProviderReplicatedExtension.swift` — Main extension entry point
- `FileProviderReplicatedEnumerator.swift` — Directory enumeration
- `WorkingSetDatabase.swift` — Tracks file metadata for sync
- SSH-backed remote filesystem appears in the iOS Files app

---

## Configuration and Settings

### Host Configuration

`BlinkConfig/BKHosts.swift` — Stores saved host definitions (hostname, port, user, key, proxy, Mosh settings). Persisted via NSKeyedArchiver.

### SSH Configuration

`BlinkConfig/BKGlobalSSHConfig.swift` — Global SSH config that merges with per-host settings. `BlinkConfig/BKSSHHost.swift` defines individual SSH host parameters.

### Key Management

`BlinkConfig/BKPubKey.swift` — SSH key storage. `BlinkConfig/SEKey.swift` — Secure Enclave key generation and usage. Keys stored in iOS Keychain via `UICKeyChainStore`.

### User Preferences

`Settings/Model/BLKDefaults.m` — Central user defaults: default theme, font, font size, keyboard settings, cursor blink, bold behavior, and many more terminal preferences.

### Themes and Fonts

- `Settings/Model/BKTheme.m` — Theme loading and management. Themes define foreground, background, and 16-color palette.
- `Settings/Model/BKFont.m` — Font registration and management. Custom fonts bundled in `Resources/Fonts/` (52 variants including Nerd Font editions).

---

## Build and Development

### Prerequisites

- Xcode 15.0+
- macOS (Apple Silicon or Intel)

### Build Steps

```bash
git clone --recursive https://github.com/user/blink.git
cd blink
./get_frameworks.sh    # Downloads precompiled libssh2, libmosh, etc.
./get_resources.sh     # Downloads additional resources
cp template_setup.xcconfig developer_setup.xcconfig
# Edit developer_setup.xcconfig with your team/signing settings
# Open Blink.xcodeproj in Xcode and build
```

### CI/CD

GitHub Actions (`.github/workflows/build.yml`):
- Runs on macOS-latest with Xcode 15.0
- Runs BlinkTests on iPad Air (5th gen) simulator
- Caches build artifacts in `xcfs/.build`

### Test Suites

| Suite | Location | Coverage |
|-------|----------|----------|
| BlinkTests | `BlinkTests/` | Command completion, session params, keys, receipts |
| SSHTests | `SSHTests/` | SSH client, SFTP, port forwarding, agents |
| BlinkCodeTests | `BlinkCodeTests/` | WebSocket server, code features |
| BlinkConfigTests | `BlinkConfigTests/` | Configuration parsing |
| BlinkFilesTests | `BlinkFilesTests/` | File operations |
| BlinkSnippetsTests | `BlinkSnippetsTests/` | Snippet management |

---

## Key Design Patterns

**WebView-based terminal rendering** — Using hterm.js in WKWebView avoids reimplementing a terminal emulator natively. The JS↔Native bridge adds complexity but gives access to Chromium's mature VT100/xterm implementation.

**Pipe-based PTY emulation** — Since iOS forbids `forkpty()`, TermDevice uses three pipe pairs to emulate stdin/stdout/stderr. This is transparent to sessions which just read/write file descriptors.

**Suspension/restoration protocol** — Terminal state (dimensions, font, theme) is archived to disk when backgrounded. Sessions can be restored without losing configuration. Mosh sessions additionally survive at the protocol level.

**Combine-based SSH** — The SSH module (`SSH/`) uses Combine publishers extensively for async operations like authentication, channel I/O, and SFTP transfers. This provides composable, cancellable async flows.

**Dual message handler bridge** — Two separate WKWebView message handlers (`interOp` for terminal I/O, `_kb` for keyboard) cleanly separate rendering concerns from input concerns.

**ios_system for Unix commands** — The `ios_system` framework (git submodule) enables running Unix commands (ls, cat, grep, etc.) within the iOS sandbox, making the built-in shell functional without SSH.
