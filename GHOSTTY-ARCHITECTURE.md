# Ghostty Architecture Overview

A comprehensive guide to understanding the ghostty codebase structure, components, and design patterns.

**IMPORTANT:** This document covers [Ghostty](https://github.com/ghostty-org/ghostty) and not the codebase in this directory.

**Purpose:** This document serves both as an onboarding resource for human developers and as a reference for AI systems working on the codebase.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [High-Level Architecture](#high-level-architecture)
3. [Core Components](#core-components)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Data Flow](#data-flow)
6. [Threading Model](#threading-model)
7. [Technology Stack](#technology-stack)
8. [Key Design Patterns](#key-design-patterns)

---

## System Overview

**Ghostty** is a fast GPU-accelerated terminal emulator written in Zig with platform-specific native UI layers. It implements a complete VT (Virtual Terminal) emulator with support for modern terminal protocols (Kitty, tmux, OSC sequences) and advanced features like hyperlinks and image rendering.

**Core Statistics:**
- **Primary Language:** Zig (~461 source files)
- **Native Layers:** Swift (macOS, ~152 files)
- **Supported Platforms:** macOS (native), Linux (GTK), WebAssembly (browser)
- **Rendering Backends:** Metal (macOS), OpenGL (cross-platform), WebGL (browser)
- **Key Dependencies:** HarfBuzz, FreeType, Oniguruma, GTK4, libadwaita

---

## High-Level Architecture

### Layered Structure

Ghostty follows a well-defined layered architecture (bottom to top):

```
┌─────────────────────────────────────────────────┐
│  Main Application (App.zig)                     │
│  - Manages multiple surfaces/windows             │
│  - Coordinates font cache sharing                │
│  - Handles desktop notifications                 │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Application Runtime Layer (apprt)              │
│  Platform-specific windowing & event handling    │
│  - GTK+ (Linux)   - Cocoa/AppKit (macOS)        │
│  - Browser/WebGL  - Embedded mode               │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│  Surface (Surface.zig)                          │
│  Single terminal instance, combines:             │
│  - Terminal engine & screen state                │
│  - Input processing (keyboard/mouse)             │
│  - Renderer instance                             │
│  - PTY session & I/O thread                      │
│  - Configuration state                           │
└────────────────────┬────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
   ┌────▼──┐  ┌─────▼────┐  ┌────▼──┐
   │Terminal│  │Renderer  │  │I/O    │
   │Engine  │  │Layer     │  │/PTY   │
   │        │  │          │  │       │
   └────┬──┘  └────┬─────┘  └──┬─────┘
        │          │           │
   ┌────▼──────────▼───────────▼─┐
   │ Font System, Input, Config   │
   │ OS Abstractions, Utilities   │
   └──────────────────────────────┘
```

### Component Categories

**I/O & System Layer** - OS abstractions, file handling, shell integration
- `/src/os/` (33 files) - Cross-platform OS operations
- `termio.zig`, `pty.zig` - Terminal I/O and pseudo-terminal management

**Rendering & Graphics** - GPU acceleration and screen output
- `/src/renderer/` (22 files) - Abstract renderer with multiple backends
- Metal (macOS native), OpenGL (cross-platform), WebGL (browser)

**Terminal Engine** - VT emulation and terminal logic
- `/src/terminal/` (49 files) - Core VT parsing, screen management, escape sequences

**Input & Configuration**
- `/src/input/` (18 files) - Key binding, input processing, mouse handling
- `/src/config/` (22 files) - Configuration system, themes, keybindings

**Font System** - Font loading, shaping, and caching
- `/src/font/` (28 files) - OpenType, HarfBuzz integration, glyph atlas

**Platform Integration**
- `/src/apprt/` (12 files) - Platform abstraction layer for windowing
- `/macos/` (152 Swift files) - Native macOS UI and integration

---

## Core Components

### 1. **Terminal Engine** (`/src/terminal/`)

Implements a complete VT emulator with modern protocol support.

**Key Files:**
- `Terminal.zig` (440 KB) - Main state machine, handles all escape sequences
- `Parser.zig` - ANSI/VT escape sequence parser (CSI, OSC, DCS, APC, SS3)
- `Screen.zig` - Terminal screen buffer, cell grid management
- `Page.zig` - Single page representation with cursor, attributes
- `PageList.zig` - Scrollback buffer management (multiple pages)
- `formatter.zig` - Output formatting for rendering

**Responsibilities:**
- Parse incoming bytes into VT escape sequences
- Maintain terminal state (cursor position, colors, attributes)
- Manage screen buffer and scrollback
- Support modern protocols: Kitty, tmux, OSC 52 (clipboard), hyperlinks
- Handle all standard ANSI modes (SRM, DECSET, etc.)

**Key Structures:**
- `Terminal` - Main state machine (1-2 MB per session)
- `Cell` - Single character cell (glyph + attributes + colors)
- `Attribute` - Cell styling (bold, italic, underline, etc.)
- `Cursor` - Position and visibility state

### 2. **Renderer Layer** (`/src/renderer/`)

Abstracts GPU rendering with pluggable backends (selected at compile time).

**Backend Types:**
- **Metal** (`/metal/`) - macOS native GPU acceleration
- **OpenGL** (`/opengl/`) - Cross-platform, widely compatible
- **WebGL** (`WebGL.zig`) - Browser-based WASM rendering

**Key Files:**
- `Renderer.zig` - Abstract interface for all backends
- Shader compilation and management (GLSL, Metal shading language)
- `Cell rendering` - Convert terminal cells to GPU primitives
- `Overlay system` - On-screen UI (cursor, selection, etc.)
- `Image rendering` - Kitty image protocol support

**Rendering Pipeline:**
1. Terminal provides cell grid + damaged regions
2. Renderer queues GPU operations asynchronously
3. Font system provides glyph bitmaps via atlas
4. GPU renders cells, overlays, images
5. Swapchain presents to screen

### 3. **Font System** (`/src/font/`)

Comprehensive font management with glyph caching and text shaping.

**Key Files:**
- `Collection.zig` - Font selection and fallback chain
- `Atlas.zig` - GPU-resident glyph bitmap cache
- `Discovery.zig` - System font enumeration
- `SharedGrid.zig` - Per-renderer-backend shared glyph cache
- OpenType parsing and HarfBuzz integration

**Features:**
- Automatic fallback fonts for missing glyphs
- Nerd font support with character-to-codepoint mapping
- GPU-resident glyph atlas (batched rasterization)
- Ligature and shaping support via HarfBuzz
- DPI-aware scaling (especially on macOS Retina)

**Font Lifecycle:**
1. System font discovery (FontConfig on Linux, native APIs on macOS)
2. Font loading into FreeType with HarfBuzz shaper
3. Glyph rasterization on-demand
4. Caching in GPU-resident atlas texture
5. Reuse across all surfaces sharing same renderer backend

### 4. **Surface** (`Surface.zig`, 243 KB)

Central component combining terminal, renderer, I/O, and input for a single view.

**Responsibilities:**
- Owns a PTY session (subprocess)
- Hosts a Terminal emulator instance
- Manages renderer state
- Processes keyboard and mouse input
- Applies configuration
- Handles resize and focus events

**Key Interactions:**
- Receives keyboard events → converts to escape sequences → sends to PTY
- Reads from PTY → feeds to Terminal parser → marks damaged cells → triggers render
- Receives mouse events → converts to escape sequences (X11, SGR) → sends to PTY
- Configuration changes → updates rendering/input behavior

**Thread Safety:**
- Main thread reads/writes surface state
- Renderer thread accesses screen buffer (read-only)
- I/O thread (termio) updates terminal state via thread-safe queue

### 5. **Input System** (`/src/input/`)

Keyboard and mouse event processing with customizable keybindings.

**Key Files:**
- `Binding.zig` (165 KB) - Complex key binding engine
- `key_encode.zig` - VT escape sequence encoding for keys
- `key_mods.zig` - Modifier key handling (shift, ctrl, alt, super)
- `Terminfo` integration for terminal capabilities
- Darwin-specific keyboard layout support

**Features:**
- Pattern matching on key combinations (modifiers + key code)
- Conditional bindings (per-app, per-mode)
- Action sequences (multiple commands per binding)
- Mouse button and wheel support (1015 mode)
- Paste buffer handling

### 6. **Configuration System** (`/src/config/`)

Declarative configuration with theme support and conditional settings.

**Key Files:**
- `Config.zig` (410 KB) - Main configuration struct and parser
- Theme management (colors, fonts, sizes)
- Command binding definitions
- Window properties and behavior

**Configuration Scope:**
- Global settings (fonts, theme, behavior)
- Per-surface overrides
- OS-specific and environment-conditional settings
- Custom shell integration

### 7. **I/O and PTY Management** (`termio.zig`, `pty.zig`)

Pseudo-terminal (PTY) management and subprocess I/O.

**Key Responsibilities:**
- Create and manage PTY pairs (master/slave)
- Spawn shell process with appropriate environment
- Handle PTY size changes (SIGWINCH)
- Read subprocess output, feed to Terminal
- Write Terminal output (escape sequences), send to subprocess
- Handle shell integration (prompt tracking, command history)

**Threading:**
- `Termio.Thread` - Dedicated I/O thread per surface
- Reads PTY non-blocking, batches updates
- Communicates with main thread via message queue

### 8. **Application Runtime** (`/src/apprt/`)

Platform abstraction layer for windowing and event handling.

**Implementations:**
- `gtk.zig` - GTK4 backend for Linux
- `cocoa.swift` (macOS) - Native AppKit integration
- `WebGL.zig` - WASM/browser environment
- `embedded.zig` - Headless/embedded mode
- `none.zig` - No UI, CLI only

**Abstraction Interface:**
- Window creation and lifecycle
- Event loop integration
- Keyboard/mouse event delivery
- Screen resize and DPI information
- Clipboard access
- Desktop notifications
- File dialogs

### 9. **Main Application** (`App.zig`)

Top-level application orchestration.

**Responsibilities:**
- Manage collection of Surface instances
- Coordinate font grid cache sharing across surfaces
- Handle application lifecycle (startup, shutdown)
- Process desktop notifications
- Manage app-level keyboard shortcuts
- Handle configuration reload
- IPC/remote control (new windows, focus, etc.)

**Key Methods:**
- `addSurface()` - Create new terminal window/tab
- `deleteSurface()` - Close terminal window/tab
- `tick()` - Main event loop heartbeat
- `updateConfig()` - Reload and apply configuration

---

## Detailed Component Analysis

### A. Terminal Engine Deep Dive

The Terminal engine is the heart of the emulator. It operates as a state machine that processes input bytes and maintains the current terminal state.

**State Management:**
- **Screen state**: Grid of cells (character + attributes)
- **Cursor state**: Position, visibility, blinking
- **Modes**: ANSI modes (SRM), DEC private modes (DECSET)
- **Colors**: Foreground/background, palette, 256-color and truecolor support
- **Attributes**: Bold, italic, underline, strikethrough, blink

**Parsing Pipeline:**
```
Raw bytes → Decoder → Parser → State Machine → Screen update
                          ↓
                    Escape sequence
                    interpretation
```

**Escape Sequence Support:**
- **CSI (Control Sequence Introducer)** - `ESC [ ... <command>`
  - Cursor movement, text attributes, screen manipulation
- **OSC (Operating System Command)** - `ESC ] ... ST`
  - Set title, color palette, hyperlinks, Kitty extensions
- **DCS (Device Control String)** - `ESC P ... ST`
  - Advanced features, Kitty keyboard protocol
- **SS3** - Single shift for keypad
- **Special sequences** - Kitty graphics protocol, tmux control mode

**Modern Protocol Support:**
- **Kitty** - Advanced graphics, keyboard handling, Unicode clipping
- **Tmux** - Control mode for multiplexer integration
- **OSC 52** - Clipboard synchronization
- **Hyperlinks** - URL detection with escape sequences

### B. Rendering Pipeline

The rendering system is designed for high performance and visual correctness.

**Rendering Layers:**

1. **Terminal → Renderer** - Surface provides screen buffer and damaged regions
2. **Renderer → Font System** - Query glyph bitmaps and metrics
3. **Font System → GPU** - Upload glyphs to atlas, cache references
4. **Renderer → GPU** - Issue draw calls for cells
5. **GPU → Screen** - Rasterize and present final image

**Cell Rendering:**
- Each cell maps to glyph from font atlas
- Color attributes determine tint shader parameters
- Position determined by character grid coordinates
- Multiple glyphs may render per logical cell (ligatures, wide chars)

**Performance Optimizations:**
- **Damage tracking** - Only update changed regions
- **Glyph atlas** - Batch GPU uploads, minimize state changes
- **Async rendering** - Renderer thread independent of main thread
- **SIMD operations** - For pixel operations and transformations

**Backend-Specific Considerations:**
- **Metal (macOS)**: Native GPU, best performance, supports advanced features
- **OpenGL**: Widely compatible, good performance, uses GLSL shaders
- **WebGL**: Browser constraints (GLSL ES 3.0), potential performance limitations

### C. Font System Architecture

The font system handles complex typography with proper fallback chains.

**Font Discovery:**
- **macOS**: Native CTFont APIs, system font directory
- **Linux**: FontConfig database, standard directories
- **Browser**: Web fonts, system fonts via CSS
- Manual font specification in config

**Font Matching:**
1. Primary font (monospace preferred)
2. Fallback fonts (in priority order)
3. Nerd font variants (for special icons)
4. Last resort: system font

**Glyph Pipeline:**
1. Terminal requests glyph for codepoint + attributes
2. Font collection finds appropriate font
3. HarfBuzz shapes sequence (handles ligatures, combining marks)
4. FreeType rasterizes glyphs
5. Atlas caches in GPU texture
6. Renderer fetches from atlas on GPU

**Shared Grid Efficiency:**
- `SharedGrid` structure shared across surfaces with same backend
- Reference counting for glyph lifetime
- Periodic cleanup of unused glyphs
- DPI-aware caching (separate caches per DPI)

### D. Input Processing Flow

Input flows from OS events through keybinding system to PTY.

**Keyboard Input:**
```
OS event → Key code + modifiers
         → Keybinding lookup
         → Action execution
         ↓
         VT escape sequence generation
         → PTY write
         ↓
         Shell/app receives key
```

**Keybinding Matching:**
- Patterns: `ctrl+c`, `alt+shift+n`, `cmd+1` (macOS)
- Conditional: per-app, per-mode, OS-specific
- Actions: new-surface, close-surface, paste, custom shell commands
- Priority: specific patterns before general patterns

**Mouse Input:**
```
OS event → Mouse position + button + modifiers
         → Mouse mode detection (from terminal)
         ↓
         X11 or SGR escape sequence
         → PTY write
         ↓
         Application receives mouse event
```

**Mouse Modes:**
- **X11 mode**: Limited to 95 columns (legacy)
- **SGR mode**: Extended, supports wheel, arbitrary coordinates
- **Pixel mode**: Kitty protocol, precise positions

### E. Configuration System

Configuration is declarative, composable, and environment-aware.

**Configuration Sources** (in priority order):
1. Command-line arguments
2. User config file (`~/.ghosttyrc` or custom path)
3. OS-specific overrides (per-platform defaults)
4. Built-in defaults

**Config Structure:**
- **Visual**: Font, size, colors, theme
- **Behavior**: Scrollback, mouse, cursor style
- **Keybindings**: Custom key sequences and actions
- **Platform**: OS-specific settings
- **Advanced**: Shell integration, protocol support

**Conditional Configuration:**
```
if os == "macos" {
    font-family = "Menlo"
}

if app == "nvim" {
    keybinding = ctrl+c:send-text(...)
}
```

---

## Data Flow

### Terminal I/O Cycle

The data flow for a typical keystroke and response:

```
1. User presses key
   ↓
2. OS delivers key event to app runtime (apprt)
   ↓
3. apprt → Surface.onKeyPress(key, mods)
   ↓
4. Surface looks up keybinding
   ↓
5. IF binding exists: execute action
   ELSE: generate VT escape sequence
   ↓
6. Surface → termio.Thread.write(bytes)
   ↓
7. termio writes to PTY master file descriptor
   ↓
8. Shell/app receives keystroke on PTY slave
   ↓
9. Shell generates output bytes
   ↓
10. termio.Thread reads from PTY master (non-blocking)
    ↓
11. termio → Surface.terminal.feed(bytes)
    ↓
12. Terminal.Parser processes escape sequences
    ↓
13. Terminal state machine updates screen buffer
    ↓
14. Surface marks cells as damaged
    ↓
15. Renderer picks up damaged region
    ↓
16. Renderer queries glyphs from font system
    ↓
17. Font system provides glyph bitmaps (cached in atlas)
    ↓
18. Renderer issues GPU draw calls
    ↓
19. GPU rasterizes and presents to screen
    ↓
20. Visual output appears
```

### Configuration Update Flow

```
User edits config file
   ↓
App detects file change (filesystem watch or periodic check)
   ↓
App.updateConfig() called
   ↓
Config.parse() reads file
   ↓
For each Surface:
   - Surface.applyConfig()
   - Update renderer state (colors, fonts)
   - Update input system (keybindings)
   - Trigger screen redraw
   ↓
Changes appear on screen
```

### Window/Surface Lifecycle

```
User creates new window (menu/keybinding/IPC)
   ↓
App.addSurface() called
   ↓
- Create PTY pair (master/slave)
- Spawn shell process
- Create Surface instance
- Create Terminal emulator
- Initialize Renderer for backend
- Create Termio.Thread for I/O
   ↓
apprt creates native window
   ↓
Surface now visible and interactive
   ↓
User closes window
   ↓
Surface.destroy()
   ↓
- Terminate PTY session
- Join Termio.Thread
- Renderer cleanup
- Remove from App.surfaces
   ↓
apprt destroys native window
```

---

## Threading Model

Ghostty uses a multi-threaded architecture for responsiveness and performance.

### Thread Hierarchy

```
┌─────────────────────────────────────────┐
│ OS Event Thread (OS-dependent)          │
│ - macOS: AppKit main thread             │
│ - Linux: GTK main thread                │
│ - Browser: JS event loop                │
└──────────────┬──────────────────────────┘
               │
               ↓
┌─────────────────────────────────────────┐
│ Main Thread (Ghostty)                   │
│ - Event dispatch from OS                │
│ - Surface lifecycle                     │
│ - Configuration updates                 │
│ - App-level logic                       │
└──────────────┬──────────────────────────┘
               │
        ┌──────┴─────────┐
        │                │
        ↓                ↓
   ┌─────────────┐  ┌──────────────────┐
   │I/O Threads  │  │Renderer Threads  │
   │(per Surface)│  │(per Surface)     │
   │- PTY I/O    │  │- GPU operations  │
   │- Read/Write │  │- Async rendering │
   └─────────────┘  └──────────────────┘
```

### Thread Responsibilities

**OS Event Thread:**
- Receives events from windowing system
- Calls into apprt callbacks
- Bridges OS to Ghostty main thread

**Main Thread:**
- Central event dispatcher
- Manages Surface collection
- Applies configuration
- Coordinates window lifecycle
- Handles high-level keyboard input processing
- Updates application state

**I/O Thread (termio):**
- Non-blocking read from PTY master
- Batches bytes for efficiency
- Feeds to Terminal parser
- Writes to PTY master
- Communicates with main thread via queue
- Manages subprocess lifecycle (SIGCHLD handling)

**Renderer Thread:**
- GPU command queue submission
- Glyph atlas updates
- Shader compilation
- Frame synchronization
- Independent from other threads

### Thread Safety

**Synchronization Mechanisms:**
- **Message queues** - Termio to main thread (PTY output)
- **Atomic operations** - Damage flags, state transitions
- **Immutable data structures** - Font metrics, config (COW)
- **Per-thread ownership** - GPU context per renderer thread
- **Lock-free algorithms** - Where possible, for high-frequency data

**Data Sharing:**
- Terminal screen buffer: Read by renderer, written by main (via termio input)
- Configuration: Read by all, written by main during reload
- Font cache: Shared read-only after initialization
- Surface collection: Owned by main thread

---

## Technology Stack

### Core Languages

| Language | Purpose | Files |
|----------|---------|-------|
| **Zig** | Primary application logic | ~461 |
| **Swift** | macOS native UI and integration | ~152 |
| **C/C++** | External libraries (HarfBuzz, FreeType, etc.) | - |
| **Metal Shading Language** | GPU shaders (macOS) | - |
| **GLSL** | GPU shaders (OpenGL/WebGL) | - |
| **Python** | Code generation and tooling | - |

### Key External Libraries

| Library | Purpose | Platform |
|---------|---------|----------|
| **HarfBuzz** | Text shaping and ligatures | All |
| **FreeType** | Font rasterization | All |
| **Oniguruma** | Regex for terminal parsing | All |
| **FontConfig** | Font discovery (Linux) | Linux |
| **GTK4** | Windowing and UI (Linux) | Linux |
| **libadwaita** | Modern GTK UI patterns | Linux |
| **libpng, zlib** | Image compression | All |
| **libxml2** | XML parsing | All |
| **wuffs** | Image decoding (safe) | All |
| **simdutf** | SIMD UTF-8 processing | All |
| **SPIRV-Cross** | Shader cross-compilation | All |

### Build System

- **Zig Build System** - Primary build orchestration
- **Xcode** - macOS compilation and signing
- **pkg-config** - Dependency detection (Linux)
- **Nix** - Reproducible builds and packaging
- **Flatpak** - Linux sandboxed distribution
- **GitHub Actions** - CI/CD

---

## Key Design Patterns

### 1. **Compile-Time Polymorphism**

Rather than runtime polymorphism (vtables), Ghostty uses Zig's `@import` and conditional compilation to select implementations at build time.

**Examples:**
- Renderer backend selection (`opengl.zig` vs `metal.zig` vs `webgl.zig`)
- App runtime selection (`gtk.zig` vs macOS native vs embedded)

**Benefits:**
- Zero runtime overhead
- Type safety with generics
- All optimization opportunities available to compiler
- Clear build-time dependencies

**Pattern:**
```zig
const renderer = switch (builtin.target.os.tag) {
    .macos => @import("renderer/metal.zig"),
    .linux => @import("renderer/opengl.zig"),
    .wasm => @import("renderer/webgl.zig"),
    else => @compileError("unsupported platform"),
};
```

### 2. **State Machine Architecture (Terminal Engine)**

The Terminal operates as a finite state machine for parsing and state transitions.

**States:**
- Ground state (processing regular characters)
- Escape sequence parsing (CSI, OSC, DCS)
- Parameter accumulation
- Final dispatch

**Transitions:**
- Characters trigger state changes
- Parameters collected and validated
- Actions executed on valid sequences
- Invalid sequences handled gracefully

**Benefits:**
- Well-defined behavior
- Handles partial input elegantly
- Easy to extend with new sequences
- Testable in isolation

### 3. **Resource Pooling (Font Atlas)**

Glyphs are cached in a GPU-resident atlas, shared across surfaces.

**Pattern:**
- Surfaces request glyphs from shared pool
- If not cached: render and upload to GPU
- Reference counting for lifecycle
- Periodic cleanup of unused entries

**Benefits:**
- Reduced GPU memory usage
- Fewer texture switches during rendering
- Efficient for multiple windows
- Transparent to renderer

### 4. **Message Passing (Threading)**

Components communicate via queues rather than shared memory with locks.

**Pattern:**
- Main thread owns terminal state
- I/O thread reads PTY, queues updates
- Main thread dequeues and applies updates
- No locks on hot paths

**Benefits:**
- Lock-free operation on main path
- Clear ownership semantics
- Easy to reason about concurrency
- Minimal synchronization overhead

### 5. **Damage Tracking (Rendering)**

Only changed regions are re-rendered, not the entire screen.

**Pattern:**
- Terminal tracks which cells changed
- Renderer accumulates damaged region
- GPU only updates affected pixels
- Clear damage after frame rendered

**Benefits:**
- Reduced GPU bandwidth
- Better battery life (especially on laptops)
- Smoother rendering under load
- Scales to large terminal sizes

### 6. **Conditional Configuration**

Configuration applies based on context (OS, running application, etc.).

**Pattern:**
```
if os == "macos" { ... }
if app == "vim" { ... }
```

**Benefits:**
- Single config file for all environments
- Platform-specific optimizations
- App-specific keybindings/behavior
- Reduces config duplication

### 7. **Escape Sequence Dispatching**

Terminal sequences are parsed into structured commands, then dispatched to handlers.

**Pattern:**
- Parser converts bytes → Sequence (CSI, OSC, etc.)
- Sequence contains command type and parameters
- Dispatcher routes to appropriate handler
- Handlers update Terminal state

**Benefits:**
- Clear separation of parsing and execution
- Easy to add new sequence types
- Testable handler logic
- Extensible for custom sequences

---

## Code Organization Quick Reference

### Finding Key Code

| Task | Location |
|------|----------|
| VT escape sequence handling | `/src/terminal/Terminal.zig` |
| Parser implementation | `/src/terminal/Parser.zig` |
| Keybinding system | `/src/input/Binding.zig` |
| Configuration parsing | `/src/config/Config.zig` |
| GPU rendering | `/src/renderer/*.zig` + backend files |
| Font loading/caching | `/src/font/*.zig` |
| PTY management | `pty.zig`, `termio.zig` |
| macOS native code | `/macos/Sources/*.swift` |
| Main event loop | `App.zig` |
| Linux GTK integration | `/src/apprt/gtk.zig` |
| Build configuration | `build.zig`, `/src/build/*.zig` |

### File Size Indicators (Large Files = Complex Logic)

| File | Size | Content |
|------|------|---------|
| `Terminal.zig` | 440 KB | Main VT state machine |
| `Config.zig` | 410 KB | Configuration system |
| `Binding.zig` | 165 KB | Keybinding engine |
| `Surface.zig` | 243 KB | Terminal view state |

---

## Extension Points

### Adding a New Rendering Backend

1. Create `/src/renderer/mynewbackend.zig`
2. Implement the Renderer interface
3. Add to compile-time selection in main build
4. Handle platform-specific setup in apprt layer

### Adding a New Escape Sequence

1. Update `Parser.zig` to recognize the sequence
2. Add handler to `Terminal.zig`
3. Test with `sequence_*.zig` test files
4. Document in Terminal comments

### Supporting a New Platform

1. Create new apprt implementation (`/src/apprt/myplatform.zig`)
2. Create new renderer backend (if needed)
3. Update build system for platform detection
4. Implement platform-specific APIs (window, events, clipboard)

### Custom Configuration Options

1. Add field to `Config` struct
2. Add parsing logic in `Config.parse()`
3. Apply in Surface/App where relevant
4. Document in config file examples

---

## Performance Considerations

### Critical Paths (Optimize These)

1. **PTY read → Terminal update → Renderer queue** (main I/O loop)
2. **Glyph lookup → Atlas cache hit** (per-character render)
3. **GPU texture update → Draw call** (frame submission)
4. **Keybinding lookup → Action execution** (per keystroke)

### Optimization Techniques

- **SIMD**: Used in font processing and color operations
- **Batching**: Glyphs batched to GPU, draw calls minimized
- **Caching**: Glyphs, configurations, font metrics
- **Async rendering**: Renderer thread independent
- **Damage tracking**: Only update changed regions

### Memory Management

- **Allocator design**: General-purpose + temporary allocators
- **Pooling**: Surfaces reuse allocations
- **Reference counting**: Font glyphs, shared resources
- **Cleanup**: Periodic GC of unused glyphs/caches

---

## Testing Strategy

### Test Locations

- **Terminal tests**: `/src/terminal/` (sequence parsing, state changes)
- **Input tests**: `/src/input/` (keybinding matching)
- **Config tests**: `/src/config/` (parsing, validation)
- **Integration tests**: `/test/` (end-to-end scenarios)

### Testing Approach

- **Unit tests**: Escape sequence parsing, keybinding logic
- **Integration tests**: PTY I/O, rendering pipeline
- **Manual testing**: Visual output, platform-specific features
- **Benchmark tests**: Performance regression detection

---

## Summary

Ghostty demonstrates professional software engineering with:

- **Clear layering** - Each component has well-defined boundaries
- **Separation of concerns** - Terminal logic, rendering, I/O cleanly separated
- **Platform abstraction** - Compile-time polymorphism for different OSes/backends
- **Performance focus** - Multi-threading, damage tracking, glyph caching
- **Extensibility** - Well-designed extension points for new features
- **Modern C-like language (Zig)** - Memory safety without garbage collection
- **Rich protocol support** - VT, Kitty, tmux, OSC, hyperlinks, images

This architecture makes the codebase maintainable, testable, and suitable for significant future development.
