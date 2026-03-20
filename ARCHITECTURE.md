# Blink Shell - Architecture Document

## Overview

**Blink Shell** is a professional-grade, desktop-quality terminal application for iOS that enables users to manage remote servers via SSH and Mosh protocols. The application is built with a modular architecture combining Objective-C and Swift, prioritizing fast terminal rendering, persistent connections, and extensive customization capabilities.

### Key Design Principles

1. **Fast Rendering**: Uses Chromium's HTerm for rapid, accurate terminal output
2. **Always-On Connectivity**: Leverages Mosh to maintain connections across network transitions
3. **Full Configurability**: Supports custom key bindings, themes, fonts, and shell configurations
4. **Modular Architecture**: Separated concerns into distinct functional modules
5. **User-Centric**: Direct app-to-terminal workflow with minimal UI friction

---

## Module Architecture

The Blink Shell project is organized into specialized modules, each with distinct responsibilities:

### Core Application Module

**`Blink/`** - Main iOS application containing UI, terminal rendering, and session management.

#### Key Components:

- **App Lifecycle**
  - `AppDelegate`: Application entry point, handles app initialization and state restoration
  - `SceneDelegate`: Manages window scenes and multi-window support (iPadOS)

- **Terminal UI Layer**
  - `TermView`: Primary WebKit-based terminal view using HTerm
  - `TermDevice`: Device interface exposing pseudo-terminal to shell
  - `TermStream`: Handles data streaming between terminal view and shell
  - `TermJS`: JavaScript bridge connecting WebKit terminal to native code
  - `TermController`: Manages terminal state and user interactions

- **Session & Connection Management**
  - `SessionRegistry`: Central registry tracking all active sessions
  - `MCPSession`: Base session protocol/interface
  - `SSHSession`: SSH connection session
  - `MoshSession`: Mosh connection session
  - `PKCard`: Physical keyboard layout management

- **UI Controllers**
  - `MenuController`: Main menu and application navigation
  - `SpaceController`: Handles split-view and multi-pane layouts
  - `StatusBarLessViewController`: Custom status bar presentation
  - `BrowserController`: Web browser integration within app

- **Features**
  - `TermController`: Terminal input/output control
  - `History`: Command history and recent commands
  - `Complete`: Shell completion and suggestions
  - `KBTracker`: Keyboard event tracking
  - `FaceCam` & `PipFaceCam`: Camera integration features
  - `FeatureFlags`: Feature toggle system for experimental features
  - `WhatsNew`: Release notes and changelog UI

- **UI State & Restoration**
  - `UIStateRestorable`: Protocol for saving/restoring UI state
  - State persistence for seamless app resumption

- **Supporting Infrastructure**
  - `DeviceInfo`: Device capabilities and information
  - `LayoutManager`: Layout and geometry management
  - `GeoManager`: Geolocation services
  - `LockView`, `StuckView`: Special view states
  - `BlinkMenu`: Application menu implementation
  - `Commands/`: Built-in shell commands (config, help, open, etc.)
  - `NonStdIO/`: Non-standard input/output handling
  - `Migrator/`: Data migration for version upgrades

---

### SSH Module

**`SSH/`** - Pure Swift implementation of SSH protocol with support for modern authentication methods and advanced features.

#### Key Components:

- **Core SSH Client**
  - `SSHClient`: Main SSH connection handler
  - `SSHClientConfig`: Configuration management for SSH connections
  - `SSHError`: Error types and handling

- **Authentication**
  - `AuthMethods`: SSH authentication strategy implementations
  - `SSHKeys`: SSH key management and operations
  - `SSHAgent`: SSH agent for key management and signing
  - `AgentConstraints`: Agent operation constraints
  - `WebAuthnKey`: WebAuthn/FIDO2 key support

- **Data Transfer Protocols**
  - `SCP`: Secure Copy Protocol implementation
  - `SFTP`: SSH File Transfer Protocol implementation
  - `Streams`: Stream-based data handling
  - `DispatchStreams`: Concurrent stream management

- **Network & Routing**
  - `NWConnection+WriterTo`: Network connection extensions
  - `SSHPortForward`: Port forwarding functionality
  - `SOCKS`: SOCKS proxy support
  - `Publishers`: Combine publishers for async SSH operations

- **Support**
  - `SSHUtils`: Utility functions
  - `SSHKeys`: Key format handling
  - `String+Extension`: String processing utilities
  - `Info.plist`: Module configuration

---

### Sessions Module

**`Sessions/`** - High-level session abstraction layer bridging terminal UI with SSH/Mosh backends.

#### Key Components:

- **Session Protocols**
  - `Session`: Base session interface/protocol
  - `MCPSession`: Multi-Connection Protocol session (Objective-C)
  - `SessionParams`: Swift session parameters and configuration

- **Session Implementations**
  - `SSHSession`: SSH-based terminal sessions
  - `MoshSession`: Mosh-based mobile shell sessions
  - `SSHCopyIDSession`: Special session for SSH key installation (ssh-copy-id)
  - `MCPSession`: Legacy MCP protocol session

- **Session Support**
  - `PKCard`: Physical keyboard mapping and layout
  - Specialized session types for different connection methods

---

### Settings & Configuration Module

**`Settings/`** - User preferences, application configuration, and settings UI.

#### UI Components:
- `SettingsHostingController`: SwiftUI-based settings interface
- `SettingsView`: Settings UI structure
- `ViewControllers/`: Settings view controller implementations

#### Data Model:
- `Model/`: Configuration data structures
- `Network/`: Network-related settings
- `Security/`: Security and key management settings

#### Configuration Framework:

**`BlinkConfig/`** - Swift framework for configuration management.

- **Host Management**
  - `BKHosts`: Host storage and retrieval
  - `BKSSHHost`: SSH host configuration
  - `BKHostsCollection`: Multiple host management

- **Key Management**
  - `BKPubKey`: Public key handling
  - `SEKey`: Secure enclave key support
  - `WebAuthnKey`: WebAuthn key support
  - `UICKeyChainStore`: iOS Keychain integration

- **Global Configuration**
  - `BKGlobalSSHConfig`: Global SSH settings
  - `BKConfig`: Main configuration interface
  - `XCConfig`: Xcode configuration utilities
  - `BlinkPaths`: File system path utilities

- **UI Support**
  - `OwnAlertController`: Custom alert presentation

---

### File Management Module

**`BlinkFiles/`** - File system operations and directory management.

Provides file listing, navigation, and manipulation for app sandbox and connected servers.

**`BlinkFileProvider/`** - Files app integration for iOS document picker.

**`BlinkFileProviderExtension/`** - File provider extension for background file operations.

**`BlinkFileProviderExtensionUI/`** - Custom UI for file provider interactions.

---

### Code/Script Management Module

**`BlinkCode/`** - Advanced code editing and IDE-like features.

Provides syntax highlighting, auto-completion, and code snippet integration.

**`BlinkSnippets/`** - Code snippet library and management.

- `Snippets/`: Snippet storage and retrieval
- Built-in and user-defined command snippets

---

### Logging & Diagnostics Module

**`BlinkLogging/`** - Structured logging infrastructure for debugging and diagnostics.

Provides logging facilities across all modules for troubleshooting and performance analysis.

---

### Supporting Modules

**`KB/`** - Keyboard input handling and smart keyboard support.

Manages physical keyboard layout detection, modifier keys, and input routing.

**`AppKitBridge/`** - macOS/AppKit integration for universal binary support.

Bridges iOS-specific code with macOS equivalents for cross-platform functionality.

**`Resources/`** - Application resources including:
- Terminal emulation HTML/JavaScript (HTerm integration)
- Font files and theme definitions
- Images, icons, and other assets
- Fonts and Themes documentation

---

## Core Architectural Patterns

### Session Lifecycle

```
User Opens App
    ↓
SessionRegistry initialized
    ↓
User connects to host
    ↓
Session created (SSHSession or MoshSession)
    ↓
TermView displays output
    ↓
User input → TermController → SSHClient/Mosh → Remote Server
Remote output → SSH/Mosh → TermStream → TermView (WebKit)
    ↓
Session persisted for state restoration
    ↓
User closes session/app
    ↓
Session cleanup & state saved
```

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interaction Layer                   │
│  (Gestures, Keyboard, Menus, Touch Input)                   │
└────────────────┬────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────────┐
│                    Terminal UI Layer                         │
│  TermView (WebKit) ↔ TermJS (JS Bridge) ↔ TermController   │
└────────────────┬────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────────┐
│               Session Management Layer                       │
│  SessionRegistry ↔ SSHSession/MoshSession                   │
└────────────────┬────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────────┐
│              Network/Protocol Layer                          │
│  SSHClient ↔ SSHAgent ↔ Mosh ↔ SFTP/SCP                     │
└────────────────┬────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────────┐
│           External Systems (Remote Servers)                 │
└─────────────────────────────────────────────────────────────┘
```

### Pseudo-Terminal Architecture

Blink provides a pseudo-terminal (PTY) interface to the iOS shell:

```
App
  ↓
TermDevice (PTY master side)
  ↓
┌─────────────────────────────────┐
│   /dev/ttys### (PTY slave)      │
│   (iOS shell environment)       │
│   - ios_system.framework        │
│   - Built-in commands           │
│   - User shell scripts          │
└─────────────────────────────────┘
```

### Configuration Architecture

```
BlinkConfig Framework
├── Host Configuration (BKHosts/BKSSHHost)
│   └── Stored in iOS Keychain via UICKeyChainStore
├── Key Management (BKPubKey/SEKey/WebAuthnKey)
│   └── Secure Enclave for private key storage
├── Global SSH Config (BKGlobalSSHConfig)
│   └── Default connection parameters
└── UI Layer (Settings)
    └── User-facing settings controllers
```

---

## Key Systems

### Terminal Rendering System

**Technology**: Chromium's HTerm (JavaScript-based terminal emulator)

**Architecture**:
1. **TermView**: WebKit container hosting HTML/JavaScript terminal
2. **TermJS Bridge**: Native ↔ JavaScript communication
3. **TermDevice**: Pseudo-terminal providing Unix shell interface
4. **TermStream**: Data routing between device and view
5. **TermController**: Higher-level terminal control and state

**Features**:
- Fast, reliable rendering with proper encoding support
- Mouse and touch input support
- Customizable fonts and themes
- Copy/paste integration
- Zoom support (pinch gesture)

### SSH Connection System

**Technology**: Swift-based SSH client (custom implementation, not libssh2-based)

**Architecture**:
1. **SSHClient**: Main connection handler with Swift Concurrency
2. **SSHClientConfig**: Per-connection configuration
3. **AuthMethods**: Strategy pattern for authentication (password, pubkey, agent, WebAuthn)
4. **SSHAgent**: Key agent managing private keys
5. **Network Layer**: NWConnection for socket communication

**Features**:
- Public key authentication (RSA, ECDSA, ED25519)
- Password authentication
- SSH agent support for key management
- Port forwarding (local, remote, dynamic)
- SOCKS proxy support
- WebAuthn/FIDO2 key support
- Known hosts verification

### Mosh Connection System

**Technology**: libmoshios framework (compiled separately)

**Purpose**: Mobile Shell for unreliable networks
- Maintains connection across network transitions
- Lower latency than SSH
- Predictive echo for input latency masking

### Session Management System

**Architecture**:
- `SessionRegistry`: Singleton managing all active sessions
- Session persistence using UIStateRestorable protocol
- Background execution via iOS background task APIs
- Session state restoration on app launch

**Responsibilities**:
- Create/destroy sessions
- Route input/output
- Manage session lifecycle
- Persist session state

### Configuration System

**Storage**:
- Hosts & SSH keys: iOS Keychain (secure)
- App settings: UserDefaults or file-based
- Theme & font customization: File-based in app documents

**Access Pattern**:
```
User Settings UI → Settings Framework → BlinkConfig
                                    ↓
                            iOS Keychain/Files
```

---

## UI Architecture

### View Hierarchy

```
SceneDelegate
├── MenuController (main navigation)
│   ├── SpaceController (multi-pane layout)
│   │   └── TermController (per-session)
│   │       ├── TermView (WebKit)
│   │       ├── StatusBar
│   │       └── Input Accessory View (SmartKeys)
│   └── Settings/Other Screens
└── Other Scenes (split-view on iPad)
```

### Input Handling

**Keyboard Input**:
- `KBTracker`: Detects physical keyboard and layout
- `SmarterKeys/`: Enhanced keyboard support
- Hardware keyboard detection and appropriate UI adjustment

**Touch Input**:
- Gesture recognizers for navigation (swipe, pinch, tap)
- Two-finger tap for new shell
- Three-finger tap for menu
- Pinch to zoom terminal

**Input Accessory View**:
- SmartKeys bar with Ctrl, Alt, and other modifiers
- Dynamic modifier key support

---

## Data Persistence

### State Restoration

The app implements UIStateRestorable protocol for persistence:
- Session information saved when backgrounded
- Restoration on next app launch
- Terminal scrollback preserved
- UI layout and preferences maintained

### Configuration Persistence

- **Hosts & Keys**: iOS Keychain (encrypted)
- **Settings**: UserDefaults or app documents
- **Terminal State**: Codable protocols for serialization

---

## Frameworks & Dependencies

### External Frameworks

**libssh2.framework**: SSH protocol library
- Compiled separately from https://github.com/holzschu/libssh2-for-iOS
- Includes OpenSSL

**libmoshios.framework**: Mobile Shell protocol
- Compiled separately from https://github.com/blinksh/build-mosh
- Includes Protobuf

**ios_system.framework**: Shell utilities
- Precompiled from https://github.com/holzschu/ios_system
- Provides Unix commands (ls, cat, grep, curl, tar, etc.)

### iOS Native Frameworks

**UIKit**: Core UI framework
**WebKit**: Terminal rendering via HTerm
**Combine**: Reactive programming and async operations
**Swift Concurrency**: async/await for async operations
**Network**: Modern network connectivity (NWConnection)
**Security**: Keychain services and cryptographic operations
**LocalAuthentication**: Biometric authentication (future)

---

## Testing Architecture

### Test Modules

**`BlinkTests/`** - Main application tests
- Terminal functionality
- Session management
- Integration tests

**`BlinkConfigTests/`** - Configuration framework tests
- Host management
- Key handling
- Settings persistence

**`BlinkSnippetsTests/`** - Snippet management tests
- Snippet storage and retrieval
- Auto-completion

**`BlinkFilesTests/`** - File operations tests
- File listing and navigation
- File provider integration

**`BlinkFileProviderTests/`** - File provider extension tests
- Background file operations
- Files app integration

**`SSHTests/`** - SSH functionality tests
- Connection establishment
- Authentication methods
- Protocol compliance

### Testing Patterns

- Unit tests for individual components
- Integration tests for subsystems
- UI tests via XCTest
- Docker-based server setup for SSH testing (SSHTests/docker/)

---

## Code Organization Conventions

### Naming Conventions

- **Objective-C**: Prefixed with `BK` or module-specific prefix
  - Example: `BKHosts`, `BKSSHHost`, `BKConfig`

- **Swift**: Use modern naming without excessive prefixes
  - Example: `SessionParams`, `SSHClient`, `AuthMethods`

### File Structure

- **Headers (.h)**: Class/protocol definitions
- **Implementation (.m/.swift)**: Implementation
- **Tests**: Named `*Tests` or `*Test.swift`
- **Categories/Extensions**: Named `ClassName+Feature`

### Module Imports

Modules are organized to minimize circular dependencies:
```
BlinkFiles
  ↓
BlinkConfig
  ↓
SSH
  ↓
Settings
  ↓
Blink (main app)
```

---

## Development Patterns

### Swift Concurrency

The SSH module uses modern Swift async/await patterns:

```swift
let result = try await sshClient.connect(to: host)
let streams = try await sshClient.openChannel()
```

### Combine Reactive Programming

Terminal and session events use Combine publishers for reactive updates.

### Protocol-Oriented Design

Extensive use of protocols for loose coupling:
- `Session`: Session protocol for different connection types
- `UIStateRestorable`: State persistence protocol
- `TermViewDeviceProtocol`: Terminal device interface

---

## Performance Considerations

### Terminal Rendering

- WebKit rendering occurs on main thread via TermJS bridge
- Data streaming optimized to batch updates
- Font size changes trigger efficient recalculation

### Network Operations

- SSH operations run on background threads via Swift Concurrency
- Mosh handles network reliability at protocol level
- Port forwarding managed efficiently with stream handling

### Memory Management

- Session objects retained by SessionRegistry
- Proper cleanup on session termination
- UIWebView memory optimization through TermView management

### Battery & Network

- Mosh reduces battery drain during WiFi transitions
- Background execution uses iOS background task APIs
- Network state monitoring for connection recovery

---

## Security Architecture

### Credential Management

- SSH private keys stored in iOS Keychain (encrypted)
- Secure Enclave support via SEKey module
- No credential logging or exposure in memory

### Network Security

- SSH protocol-enforced encryption
- Known hosts verification for MITM prevention
- Support for various authentication methods
- WebAuthn/FIDO2 hardware key support

### Authentication Methods

Priority order (configurable):
1. Public key (SSH agent or stored)
2. WebAuthn/FIDO2 hardware keys
3. Password authentication
4. Keyboard-interactive (for MFA)

---

## File Organization

```
blink/
├── Blink/                      # Main iOS app
├── Sessions/                   # Session management
├── SSH/                        # SSH protocol
├── Settings/                   # Settings UI
├── BlinkConfig/                # Configuration framework
├── BlinkFiles/                 # File management
├── BlinkFileProvider*/         # Files app integration
├── BlinkCode/                  # Code editing features
├── BlinkSnippets/              # Snippet management
├── BlinkLogging/               # Logging infrastructure
├── KB/                         # Keyboard handling
├── AppKitBridge/               # macOS support
├── Resources/                  # App resources
├── Frameworks/                 # External frameworks
├── Tests/                      # Various test modules
├── Blink.xcodeproj/            # Xcode project
├── ARCHITECTURE.md             # This document
├── README.md                   # User documentation
├── BUILD.md                    # Build instructions
└── CHANGELOG.md                # Version history
```

---

## Key Design Decisions

### Why WebKit + HTerm for Terminal?

Instead of building a custom terminal renderer:
- HTerm is proven, fast, and reliable (from Chromium)
- Proper encoding support for all terminal types
- Easy theme and font customization
- JavaScript bridge provides flexible extensibility

### Why Custom SSH Client (not libssh2)?

- Better Swift integration with async/await
- Modern authentication support (WebAuthn)
- Lighter memory footprint
- More control over SSH agent integration

### Why Modular Architecture?

- Clear separation of concerns
- Independent testing of subsystems
- Easier to maintain and extend
- Framework boundaries enable feature modules
- Supports code sharing (BlinkConfig used by multiple apps)

### Configuration in Keychain + Defaults

- Keychain: Secure storage for credentials and keys
- UserDefaults/Files: Non-sensitive settings and preferences
- Provides appropriate security while maintaining usability

---

## Integration Points

### External Systems

1. **Remote SSH Servers**: Via SSHClient/libssh2
2. **Mosh Servers**: Via libmoshios
3. **iOS Files App**: Via BlinkFileProvider
4. **iOS Settings**: Keyboard, display, accessibility
5. **Pasteboard**: Copy/paste integration
6. **Keychain**: Secure credential storage
7. **Local Execution**: ios_system.framework commands

### Inter-Module Communication

- **Notifications**: State changes and events
- **Delegates**: Protocol-based callbacks
- **Publishers/Subscribers**: Reactive data flow
- **Direct Calls**: Simple function invocation for framework APIs

---

## Future Extension Points

### Areas for Extension

1. **Alternative Terminal Rendering**: Plugin for different terminal engines
2. **Additional Auth Methods**: GSSAPI, kerberos integration
3. **Protocol Support**: OpenSSH, ProxyJump, etc.
4. **AI Integration**: GPT-based command suggestions
5. **Snippet Marketplace**: Sharing and discovery
6. **Custom Themes**: More sophisticated theme system
7. **Plugin System**: User-provided commands/scripts

### Architectural Flexibility

The modular design supports:
- Adding new session types (Session protocol)
- Alternative authentication (AuthMethods strategy)
- New UI features (within Blink module)
- Backend integration (via Combine publishers)

---

## Contributing Guidelines

### Code Standards

- Follow Xcode's automatic formatting
- Use `.clang-format` for Objective-C consistency
- Swift code should follow Swift style guidelines
- Comprehensive comments for complex algorithms

### Adding New Features

1. **Identify Module**: Determine which module the feature belongs to
2. **Design Interfaces**: Define protocols/interfaces first
3. **Implement**: Add implementation with tests
4. **Integration**: Connect to existing systems
5. **Testing**: Unit tests + integration tests
6. **Documentation**: Update this document if adding major features

### Testing Requirements

- Unit tests for new functionality
- Integration tests for cross-module features
- Manual testing on actual iOS devices
- Performance testing for terminal rendering

---

## Resources & Documentation

- **README.md**: User-facing documentation
- **BUILD.md**: Building from source
- **CHANGELOG.md**: Version history
- **FontsAndThemes.md**: Customization guide
- **GitHub Issues**: Bug reports and feature requests

---

## Version History

This document describes the architecture as of Blink Shell v18.4.4+. The architecture has evolved to support:
- Modern Swift concurrency patterns
- WebAuthn/FIDO2 keys
- Improved Mosh integration
- Enhanced file provider support
- Better keyboard handling on iPadOS

Check CHANGELOG.md for implementation details of specific features.
