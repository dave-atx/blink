# ghostty-web Architecture Overview

> A comprehensive guide for onboarding new developers (human and AI) to the ghostty-web codebase.

ghostty-web is a web-based terminal emulator that compiles [Ghostty](https://github.com/ghostty-org/ghostty)'s battle-tested VT100 parser to WebAssembly and wraps it with an [xterm.js](https://xtermjs.org/)-compatible TypeScript API. It is designed as a **drop-in replacement for xterm.js** — you can migrate by changing your import from `@xterm/xterm` to `ghostty-web`.

Created by [Coder](https://coder.com) for [Mux](https://github.com/coder/mux), but designed for general use. MIT licensed. Zero runtime dependencies; ~400KB WASM bundle.

**IMPORTANT:** This document covers [ghostty-web](https://github.com/coder/ghostty-web) and not the codebase in this directory.

---

## Table of Contents

1. [High-Level Architecture](#1-high-level-architecture)
2. [Project Structure](#2-project-structure)
3. [Technology Stack](#3-technology-stack)
4. [Core Components](#4-core-components)
5. [Data Flow](#5-data-flow)
6. [WASM Integration](#6-wasm-integration)
7. [Rendering Pipeline](#7-rendering-pipeline)
8. [Input Handling](#8-input-handling)
9. [Integrating ghostty-web Into an Existing Project](#9-integrating-ghostty-web-into-an-existing-project)
10. [Public API Reference](#10-public-api-reference)
11. [Addon System](#11-addon-system)
12. [Testing](#12-testing)
13. [Build System](#13-build-system)
14. [Development Workflow](#14-development-workflow)
15. [Critical Gotchas](#15-critical-gotchas)

---

## 1. High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│  Your Application                                        │
│                                                          │
│   term.onData(data => ws.send(data))   ← user input     │
│   ws.onmessage = e => term.write(e.data) ← shell output │
│                                                          │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  Terminal  (lib/terminal.ts)                              │
│  xterm.js-compatible public API                          │
│  Events, lifecycle, addon management                     │
│                                                          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐  │
│  │ InputHandler │ │CanvasRenderer│ │ SelectionManager │  │
│  │ keyboard →   │ │ cells →      │ │ mouse drag →     │  │
│  │ escape seqs  │ │ canvas pixels│ │ text selection   │  │
│  └──────┬───────┘ └──────▲───────┘ └──────────────────┘  │
│         │                │                                │
│  ┌──────▼────────────────┴───────────────────────────┐   │
│  │  GhosttyTerminal  (lib/ghostty.ts)                │   │
│  │  WASM wrapper — VT100 state machine, screen       │   │
│  │  buffer, scrollback, cursor, SGR attributes       │   │
│  └───────────────────────┬───────────────────────────┘   │
│                          │                                │
│  ┌───────────────────────▼───────────────────────────┐   │
│  │  ghostty-vt.wasm  (404 KB)                        │   │
│  │  Ghostty's Zig/C terminal emulator compiled to    │   │
│  │  WebAssembly — the same code as the native app    │   │
│  └───────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

**Key design decisions:**

- **WASM handles the hard part** — all VT100/ANSI escape sequence parsing, terminal state management, and screen buffer operations happen in Ghostty's proven native code compiled to WASM.
- **TypeScript handles the UI** — rendering, input capture, selection, clipboard, and the public API are all TypeScript, making them easy to extend and debug.
- **No built-in PTY** — ghostty-web is a pure terminal emulator. It doesn't know how to connect to a shell. Your application bridges `term.onData()` (user input) and `term.write()` (shell output) to whatever transport you choose (WebSocket, SSH, etc.).

---

## 2. Project Structure

```
ghostty-web/
├── lib/                              # Main source code
│   ├── index.ts                      # Public API entry point + WASM init
│   ├── terminal.ts                   # Terminal class (xterm.js API)
│   ├── ghostty.ts                    # WASM wrapper (Ghostty, GhosttyTerminal, KeyEncoder)
│   ├── renderer.ts                   # Canvas 2D renderer (CanvasRenderer)
│   ├── input-handler.ts              # Keyboard/mouse → escape sequences (InputHandler)
│   ├── selection-manager.ts          # Text selection + clipboard (SelectionManager)
│   ├── buffer.ts                     # xterm.js-compatible buffer API (BufferNamespace)
│   ├── types.ts                      # WASM ABI type definitions (GhosttyCell, CellFlags, etc.)
│   ├── interfaces.ts                 # xterm.js-compatible TypeScript interfaces
│   ├── event-emitter.ts              # Typed event system (EventEmitter<T>)
│   ├── link-detector.ts              # Link hover/click detection coordinator
│   ├── providers/
│   │   ├── osc8-link-provider.ts     # OSC 8 hyperlink detection
│   │   └── url-regex-provider.ts     # Plain-text URL detection
│   ├── addons/
│   │   └── fit.ts                    # FitAddon — auto-size terminal to container
│   ├── test-helpers.ts               # Shared test utilities
│   └── *.test.ts                     # Test files (co-located with source)
│
├── demo/                             # Interactive demo application
│   ├── index.html                    # Shell terminal (requires WebSocket PTY server)
│   ├── colors-demo.html              # ANSI color showcase (standalone)
│   ├── scrollbar-test.html           # Scrollbar behavior test
│   ├── bin/demo.js                   # Node.js HTTP + WebSocket + PTY server
│   └── package.json                  # Demo-specific dependencies (@ghostty-web/demo)
│
├── scripts/
│   └── build-wasm.sh                 # Compiles Ghostty → ghostty-vt.wasm (requires Zig)
│
├── patches/
│   └── ghostty-wasm-api.patch        # Minimal patch for Ghostty submodule
│
├── ghostty/                          # Git submodule: ghostty-org/ghostty
├── ghostty-vt.wasm                   # Pre-built WASM binary (committed to repo)
│
├── bench/versus.ts                   # Performance benchmarks (vs xterm.js)
│
├── package.json                      # NPM package config
├── tsconfig.json                     # TypeScript config (ES2020, strict)
├── vite.config.js                    # Vite build config (ESM + UMD output)
├── biome.json                        # Biome linter config
├── .prettierrc                       # Prettier formatter config
├── bunfig.toml                       # Bun test config (happy-dom preload)
└── flake.nix                         # Nix dev environment
```

---

## 3. Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Language | TypeScript 5.9 | All source code |
| Terminal parser | Ghostty (Zig/C → WASM) | VT100 state machine, screen buffer |
| Rendering | Canvas 2D API | Drawing terminal cells at 60 FPS |
| Build/bundle | Vite 4.5 | ESM + UMD library output |
| Runtime/tests | Bun | Package manager, test runner |
| WASM compiler | Zig 0.15.2 | Compiles Ghostty to WebAssembly |
| Test DOM | Happy DOM | Browser API emulation in tests |
| Linter | Biome | Code quality checks |
| Formatter | Prettier | Code style enforcement |

**Runtime dependencies: zero.** All dependencies are dev-only.

---

## 4. Core Components

### 4.1 Terminal (`lib/terminal.ts`)

The main class users interact with. Implements `ITerminalCore` (xterm.js-compatible interface).

**Responsibilities:**
- Public API surface (open, write, resize, dispose, etc.)
- Event emission (onData, onResize, onBell, onTitleChange, etc.)
- Coordinates the other components (renderer, input handler, selection manager)
- Manages the render loop (`requestAnimationFrame`)
- Addon lifecycle management
- Link detection coordination

### 4.2 GhosttyTerminal (`lib/ghostty.ts`)

TypeScript wrapper around the WASM terminal instance.

**Responsibilities:**
- Creates/destroys WASM terminal instances
- Writes data to the terminal (escape sequence processing happens in WASM)
- Reads terminal state: viewport cells, cursor position, scrollback
- Manages WASM memory (allocation, deallocation, buffer reuse)
- Dirty tracking via RenderState API
- Terminal mode queries (alternate screen, bracketed paste, mouse tracking)
- Hyperlink URI extraction from WASM

**Key optimization — RenderState API:**
Instead of crossing the WASM boundary per-row, GhosttyTerminal uses a bulk API:
1. `update()` — one WASM call syncs all render state
2. `getViewport()` — one WASM call returns ALL cells for the visible viewport
3. `isRowDirty(y)` — check which rows changed (no WASM call, reads cached state)
4. `markClean()` — reset dirty flags after rendering

### 4.3 CanvasRenderer (`lib/renderer.ts`)

Draws terminal cells to an HTML Canvas element.

**Responsibilities:**
- Font metrics measurement (width, height, baseline)
- DPI-aware canvas sizing (`devicePixelRatio` scaling)
- Two-pass line rendering (backgrounds first, then text)
- Color support: 16 ANSI + 256 palette + RGB
- Text styles: bold, italic, underline, strikethrough, blink, faint, inverse, invisible
- Cursor rendering (block, underline, bar) with optional blinking
- Selection highlighting (integrated into cell rendering, not overlay)
- Scrollbar rendering with fade animation
- Link hover underlines (OSC 8 and regex-detected URLs)

### 4.4 InputHandler (`lib/input-handler.ts`)

Converts browser keyboard and mouse events into terminal escape sequences.

**Responsibilities:**
- `KeyboardEvent.code` → USB HID Key enum mapping
- Modifier handling (Ctrl, Alt, Shift, Meta)
- Ghostty's KeyEncoder for complex key combinations
- Kitty keyboard protocol support
- Mouse tracking modes (1000, 1002, 1003) with SGR encoding
- IME/composition input handling
- Bracketed paste mode

### 4.5 SelectionManager (`lib/selection-manager.ts`)

Handles text selection via mouse interaction.

**Responsibilities:**
- Click-and-drag selection
- Double-click word selection
- Auto-scroll during selection drag
- Clipboard integration (copy)
- Selection coordinate tracking for renderer
- Programmatic selection API (select, selectAll, selectLines)

### 4.6 Buffer API (`lib/buffer.ts`)

xterm.js-compatible read-only interface to terminal buffer contents.

**Responsibilities:**
- `IBuffer` / `IBufferLine` / `IBufferCell` interfaces
- Wraps WASM terminal state for external consumption
- Supports normal buffer (with scrollback) and alternate buffer
- `onBufferChange` event when switching between normal/alternate screens

### 4.7 Event System (`lib/event-emitter.ts`)

Typed event emitter following xterm.js conventions.

```typescript
// Creating events
private dataEmitter = new EventEmitter<string>();
public readonly onData = this.dataEmitter.event;

// Firing events
this.dataEmitter.fire('user input data');

// Subscribing (returns IDisposable)
const disposable = term.onData(data => console.log(data));
disposable.dispose(); // Unsubscribe
```

### 4.8 Link Detection (`lib/link-detector.ts`, `lib/providers/`)

Detects and makes clickable links within terminal output.

**Providers:**
- **OSC8LinkProvider** — detects explicit hyperlinks embedded via OSC 8 escape sequences
- **UrlRegexProvider** — detects plain-text URLs (http://, https://, mailto:, etc.)
- **Custom providers** — implement `ILinkProvider` interface

Links are underlined on hover and opened on Ctrl/Cmd+Click.

---

## 5. Data Flow

### 5.1 Output Path (shell → screen)

```
Shell stdout → [your transport] → term.write(data)
  → GhosttyTerminal.write(data)
    → WASM: ghostty_terminal_write() — parses escape sequences, updates screen buffer
  → requestAnimationFrame callback
    → GhosttyTerminal.update() — syncs render state, marks dirty rows
    → GhosttyTerminal.getViewport() — returns all cells in one WASM call
    → CanvasRenderer.render()
      → Pass 1: renderCellBackground() for each dirty row
      → Pass 2: renderCellText() for each dirty row
      → renderCursor()
      → renderScrollbar()
    → GhosttyTerminal.markClean()
  → processTerminalResponses() — check for DSR replies, fire onData
```

### 5.2 Input Path (keyboard → shell)

```
KeyboardEvent on container
  → InputHandler.handleKeyDown()
    → Simple printable char? → fire onData directly
    → Complex key? → KeyEncoder.encode(event) → WASM generates escape sequence
  → term.onData fires with escape sequence string
  → [your transport] → shell stdin
```

### 5.3 Mouse Input Path

```
MouseEvent on canvas
  → InputHandler.handleMouse*()
    → Convert pixel coordinates to cell coordinates
    → Check terminal mouse tracking mode (1000/1002/1003)
    → Encode mouse event as SGR or X10 sequence
  → term.onData fires
```

---

## 6. WASM Integration

### 6.1 Architecture

Ghostty's terminal emulator is written in Zig/C. A small patch (`patches/ghostty-wasm-api.patch`) exposes additional WASM-friendly functions. The Zig code is compiled to `ghostty-vt.wasm` using `scripts/build-wasm.sh`.

The WASM binary is committed to the repo (404 KB). You only need to rebuild it when updating the Ghostty version or modifying the patch.

### 6.2 What Lives in WASM vs TypeScript

| WASM (Ghostty) | TypeScript |
|----------------|------------|
| VT100/ANSI state machine | Canvas rendering |
| Screen buffer (cell grid) | Keyboard event capture |
| Scrollback buffer | Mouse event handling |
| Cursor tracking | Text selection/clipboard |
| SGR attribute parsing | Public API (xterm.js compat) |
| Key encoding | Addon system |
| Terminal mode management | Link detection |
| Grapheme cluster handling | WebSocket/transport glue |

### 6.3 WASM Memory Model

The WASM module exports linear memory. TypeScript reads/writes this memory via typed arrays:

```typescript
// Allocate memory in WASM
const ptr = exports.ghostty_wasm_alloc_u8_array(size);

// Write data to WASM memory
new Uint8Array(exports.memory.buffer).set(data, ptr);

// Call WASM function
exports.ghostty_terminal_write(handle, ptr, size);

// Free WASM memory
exports.ghostty_wasm_free_u8_array(ptr, size);
```

**Cell data structure (16 bytes per cell):**

| Offset | Type | Field | Description |
|--------|------|-------|-------------|
| 0 | u32 | codepoint | Unicode codepoint |
| 4 | u8 | fg_r | Foreground red |
| 5 | u8 | fg_g | Foreground green |
| 6 | u8 | fg_b | Foreground blue |
| 7 | u8 | bg_r | Background red |
| 8 | u8 | bg_g | Background green |
| 9 | u8 | bg_b | Background blue |
| 10 | u8 | flags | CellFlags bitfield |
| 11 | u8 | width | Cell width (0=spacer for wide chars) |
| 12 | u16 | hyperlink_id | OSC 8 link ID |
| 14 | u8 | grapheme_len | Multi-codepoint grapheme flag |

**CellFlags:**
```
BOLD           = 1 << 0
ITALIC         = 1 << 1
UNDERLINE      = 1 << 2
STRIKETHROUGH  = 1 << 3
BLINK          = 1 << 4
INVERSE        = 1 << 5
INVISIBLE      = 1 << 6
FAINT          = 1 << 7
```

### 6.4 Cell Pool Optimization

To avoid garbage collection pressure, `GhosttyTerminal` pre-allocates a pool of cell objects (`this.cellPool`). Each frame, `getViewport()` writes into the existing pool objects rather than creating new ones. This means zero allocation per render frame after warmup.

---

## 7. Rendering Pipeline

### 7.1 Two-Pass Rendering

Each line is rendered in two passes:

1. **Pass 1 — Backgrounds:** Draw background rectangles for every cell
2. **Pass 2 — Text + Decorations:** Draw glyphs, underlines, strikethrough, link indicators

**Why two passes?** Complex scripts like Devanagari have combining marks (vowel signs, etc.) that extend **left** of the base character into the previous cell's visual area. If backgrounds and text were drawn per-cell in a single pass, cell N's background would cover the left-extending portion of cell N-1's glyph.

### 7.2 Dirty Tracking

Only changed rows are redrawn each frame:

1. `GhosttyTerminal.update()` queries WASM for dirty state (FULL, PARTIAL, or NONE)
2. For PARTIAL dirty state, `isRowDirty(y)` checks specific rows
3. Additional rows are marked dirty for: cursor movement, selection changes, link hover changes
4. Adjacent rows (y-1, y+1) of dirty rows are also redrawn to handle glyph overflow
5. After rendering, `markClean()` resets all dirty flags

### 7.3 Font Metrics

Measured once at initialization using an offscreen canvas:

```
cellWidth  = Math.ceil(measureText('M').width)
cellHeight = Math.ceil(ascent + descent) + 2px padding
baseline   = Math.ceil(ascent) + 1px offset
```

The 2px padding accounts for glyph overflow (descenders, anti-aliasing). DPI scaling is applied via `canvas.width = cssWidth * devicePixelRatio`.

### 7.4 Scrollback Rendering

When the user scrolls up (via mouse wheel):
- Upper portion of viewport shows scrollback lines
- Lower portion shows the active screen
- The renderer fetches from `scrollbackProvider.getScrollbackLine()` or `buffer.getLine()` depending on position
- A scrollbar is rendered with configurable opacity for fade effects

---

## 8. Input Handling

### 8.1 Keyboard

The `InputHandler` captures `keydown` events on the terminal's container element:

1. **Simple printable characters** (no Ctrl/Alt modifier): sent directly as UTF-8 strings
2. **Simple special keys** (Tab, Enter, Backspace, Escape): sent as hardcoded byte sequences
3. **Complex keys** (arrows, function keys, modified keys): encoded using Ghostty's `KeyEncoder` WASM function, which correctly handles:
   - Standard ANSI escape sequences
   - Kitty keyboard protocol (when enabled by the running application)
   - Application cursor mode (DECCKM)
   - xterm modifyOtherKeys

### 8.2 Mouse

Mouse tracking is optional and controlled by the running application via escape sequences:

| Mode | DEC Number | Behavior |
|------|------------|----------|
| Normal | 1000 | Report button press/release |
| Button Motion | 1002 | Report button motion while pressed |
| Any Motion | 1003 | Report all mouse motion |
| SGR Extended | 1006 | Extended coordinate format (>255 columns) |

Pixel coordinates are converted to cell coordinates:
```
cellX = Math.floor(pixelX / cellWidth) + 1  // 1-based
cellY = Math.floor(pixelY / cellHeight) + 1 // 1-based
```

### 8.3 IME / Composition

For CJK and other input methods:
- `compositionstart` / `compositionupdate` / `compositionend` events handle IME input
- A hidden `<textarea>` element receives composition input
- De-duplication logic prevents double-firing from overlapping event sources

### 8.4 Clipboard

- **Paste:** captured via `paste` event; wrapped in bracketed paste escape sequences if the application has enabled mode 2004
- **Copy:** `SelectionManager.copySelection()` writes selected text to clipboard via `navigator.clipboard.writeText()`

---

## 9. Integrating ghostty-web Into an Existing Project

This section provides detailed guidance for embedding ghostty-web as a terminal component in your application.

### 9.1 Installation

```bash
npm install ghostty-web
# or
bun add ghostty-web
# or
yarn add ghostty-web
```

### 9.2 Minimal Integration

```typescript
import { init, Terminal } from 'ghostty-web';
import { FitAddon } from 'ghostty-web'; // Optional: auto-sizing

// 1. Initialize WASM (once per application, before creating any terminals)
await init();

// 2. Create a terminal instance
const term = new Terminal({
  fontSize: 14,
  fontFamily: 'Monaco, Menlo, "Courier New", monospace',
  cursorBlink: true,
  scrollback: 10000,
  theme: {
    background: '#1a1b26',
    foreground: '#a9b1d6',
  },
});

// 3. (Optional) Load FitAddon for responsive sizing
const fitAddon = new FitAddon();
term.loadAddon(fitAddon);

// 4. Mount to a DOM element
term.open(document.getElementById('terminal-container'));

// 5. Fit to container size
fitAddon.fit();
fitAddon.observeResize(); // Auto-fit on container resize

// 6. Connect to your data source
term.onData((data) => {
  // User typed something — send to your backend
  websocket.send(data);
});

websocket.onmessage = (event) => {
  // Backend sent output — write to terminal
  term.write(event.data);
};

// 7. Handle resize
term.onResize(({ cols, rows }) => {
  // Inform backend of new terminal dimensions
  websocket.send(JSON.stringify({ type: 'resize', cols, rows }));
});
```

### 9.3 WASM Asset Handling

The `ghostty-vt.wasm` file (~400 KB) must be loadable by the browser at runtime. How you handle this depends on your bundler:

**Vite** (works out of the box):
- WASM path is auto-resolved via `import.meta.url`
- No additional configuration needed

**Webpack / Rollup / Other bundlers:**
- Copy `node_modules/ghostty-web/ghostty-vt.wasm` to your output directory
- Ensure it's served with MIME type `application/wasm`
- If the auto-discovery fails, pass a custom path:
  ```typescript
  import { Ghostty, Terminal } from 'ghostty-web';
  const ghostty = await Ghostty.load('/assets/ghostty-vt.wasm');
  const term = new Terminal({ ghostty });
  ```

**Static file servers:**
- Copy the WASM file alongside your JS bundle
- Ensure your server serves `.wasm` files with the correct MIME type

### 9.4 Container Element Requirements

The element you pass to `term.open()` needs:

- **Must exist in the DOM** at the time `open()` is called
- **Any HTML element works** — a `<div>` is typical
- **Size matters** — the terminal's pixel dimensions are determined by font metrics and cols/rows. Use `FitAddon` to automatically calculate the correct cols/rows for the container size
- **ghostty-web will add attributes** to the container: `tabindex="0"`, `contenteditable="true"`, `role="textbox"`, `aria-label`, `aria-multiline`
- **No CSS required** — the terminal creates its own `<canvas>` and `<textarea>` inside the container

```html
<!-- Minimal container -->
<div id="terminal" style="width: 100%; height: 400px;"></div>
```

### 9.5 Backend Communication Protocol

ghostty-web doesn't prescribe a transport protocol. The demo app uses a simple WebSocket protocol that works well:

**Browser → Server:**
| Type | Format | Example |
|------|--------|---------|
| User input | Raw string | `"ls -la\r"` |
| Escape sequences | Raw string | `"\x1b[A"` (arrow up) |
| Resize | JSON | `{"type":"resize","cols":120,"rows":35}` |

**Server → Browser:**
| Type | Format | Example |
|------|--------|---------|
| Shell output | Raw string | `"drwxr-xr-x  5 user...\r\n"` |

**Minimal Node.js WebSocket server** (see `demo/bin/demo.js` for the full implementation):
```javascript
import pty from '@lydell/node-pty';
import { WebSocketServer } from 'ws';

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (ws, req) => {
  const url = new URL(req.url, 'http://localhost');
  const cols = parseInt(url.searchParams.get('cols') || '80');
  const rows = parseInt(url.searchParams.get('rows') || '24');

  const shell = pty.spawn('bash', [], {
    cols, rows,
    name: 'xterm-256color',
    env: process.env,
  });

  // PTY → Browser
  shell.onData(data => ws.send(data));

  // Browser → PTY
  ws.on('message', data => {
    const msg = data.toString();
    try {
      const json = JSON.parse(msg);
      if (json.type === 'resize') {
        shell.resize(json.cols, json.rows);
        return;
      }
    } catch {}
    shell.write(msg);
  });

  ws.on('close', () => shell.kill());
});
```

### 9.6 Migrating from xterm.js

ghostty-web aims for API compatibility with xterm.js. For most projects, migration is:

1. **Change the import:**
   ```diff
   - import { Terminal } from '@xterm/xterm';
   + import { init, Terminal } from 'ghostty-web';
   ```

2. **Add WASM initialization:**
   ```diff
   + await init(); // Add before first Terminal creation
     const term = new Terminal(options);
   ```

3. **Remove xterm.js CSS import** (ghostty-web renders to Canvas, no CSS needed):
   ```diff
   - import '@xterm/xterm/css/xterm.css';
   ```

4. **Update addon imports** (FitAddon is built-in):
   ```diff
   - import { FitAddon } from '@xterm/addon-fit';
   + import { FitAddon } from 'ghostty-web';
   ```

**Known differences from xterm.js:**
- Must call `await init()` before creating terminals (WASM loading)
- Canvas-based rendering only (no DOM renderer)
- Some advanced xterm.js options may not be supported yet
- WebGL addon not needed (Canvas renderer is already fast)

### 9.7 Multiple Terminal Instances

You can create multiple terminals from a single WASM initialization:

```typescript
await init(); // Once

const term1 = new Terminal();
term1.open(document.getElementById('terminal-1'));

const term2 = new Terminal();
term2.open(document.getElementById('terminal-2'));
```

Each `Terminal` creates its own `GhosttyTerminal` WASM instance with independent state.

### 9.8 Lifecycle Management

```typescript
// Create
await init();
const term = new Terminal(options);
term.open(container);

// Use
term.write('Hello\r\n');
term.resize(100, 30);
term.focus();

// Cleanup (important — frees WASM memory, removes DOM elements and listeners)
term.dispose();
```

Always call `dispose()` when removing a terminal. This:
- Stops the render loop
- Disposes all loaded addons
- Removes the canvas and textarea from the DOM
- Removes all event listeners
- Frees the WASM terminal memory

### 9.9 Framework Integration Examples

**React:**
```tsx
import { useEffect, useRef } from 'react';
import { init, Terminal } from 'ghostty-web';
import { FitAddon } from 'ghostty-web';

function TerminalComponent({ wsUrl }: { wsUrl: string }) {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    let term: Terminal;
    let ws: WebSocket;

    async function setup() {
      await init();
      term = new Terminal({ cursorBlink: true, fontSize: 14 });
      const fitAddon = new FitAddon();
      term.loadAddon(fitAddon);
      term.open(containerRef.current!);
      fitAddon.fit();
      fitAddon.observeResize();

      ws = new WebSocket(`${wsUrl}?cols=${term.cols}&rows=${term.rows}`);
      term.onData(data => ws.send(data));
      term.onResize(size => ws.send(JSON.stringify({ type: 'resize', ...size })));
      ws.onmessage = e => term.write(e.data);
    }

    setup();

    return () => {
      ws?.close();
      term?.dispose();
    };
  }, [wsUrl]);

  return <div ref={containerRef} style={{ width: '100%', height: '100%' }} />;
}
```

**Vue (Composition API):**
```vue
<template>
  <div ref="container" style="width: 100%; height: 100%"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { init, Terminal, FitAddon } from 'ghostty-web';

const container = ref(null);
let term, ws;

onMounted(async () => {
  await init();
  term = new Terminal({ cursorBlink: true });
  const fitAddon = new FitAddon();
  term.loadAddon(fitAddon);
  term.open(container.value);
  fitAddon.fit();
  fitAddon.observeResize();

  ws = new WebSocket(`ws://localhost:8080/ws?cols=${term.cols}&rows=${term.rows}`);
  term.onData(data => ws.send(data));
  ws.onmessage = e => term.write(e.data);
});

onUnmounted(() => {
  ws?.close();
  term?.dispose();
});
</script>
```

### 9.10 Bundle Size Impact

| Asset | Size (raw) | Size (gzipped) |
|-------|-----------|----------------|
| ghostty-web.js (ESM) | ~100 KB | ~30 KB |
| ghostty-vt.wasm | ~400 KB | ~200 KB |
| **Total** | **~500 KB** | **~230 KB** |

The WASM file is loaded asynchronously during `init()`, so it doesn't block your initial page load.

---

## 10. Public API Reference

### 10.1 Module Exports

```typescript
// Initialization
export async function init(): Promise<void>;

// Main class
export class Terminal implements ITerminalCore;

// Types (xterm.js compatible)
export type { ITerminalOptions, ITheme, ITerminalAddon, ITerminalCore,
  IDisposable, IEvent, IBufferRange, IKeyEvent, IUnicodeVersionProvider };

// WASM access (advanced)
export { Ghostty, GhosttyTerminal, KeyEncoder, CellFlags, DirtyState };

// Low-level components (custom integrations)
export { CanvasRenderer, InputHandler, EventEmitter, SelectionManager };

// Addons
export { FitAddon };

// Link providers
export { OSC8LinkProvider, UrlRegexProvider, LinkDetector };
```

### 10.2 Terminal Class

**Properties:**
- `cols: number` — current column count
- `rows: number` — current row count
- `element?: HTMLElement` — the container element (set after `open()`)
- `textarea?: HTMLTextAreaElement` — hidden input element
- `buffer: IBufferNamespace` — access to terminal buffer contents
- `options: ITerminalOptions` — reactive options (changes apply immediately via Proxy)

**Lifecycle:**
- `open(parent: HTMLElement): void` — mount terminal to DOM
- `dispose(): void` — cleanup everything

**I/O:**
- `write(data: string | Uint8Array, callback?): void` — write data to terminal
- `writeln(data: string): void` — write data + newline
- `paste(text: string): void` — paste with bracketed paste support
- `input(data: string, wasUserInput?: boolean): void` — programmatic input
- `clear(): void` — clear screen
- `reset(): void` — full terminal reset

**Viewport:**
- `scrollToTop(): void`
- `scrollToBottom(): void`
- `scrollToLine(line: number): void`
- `scrollLines(amount: number): void`
- `scrollPages(amount: number): void`

**Selection:**
- `getSelection(): string`
- `hasSelection(): boolean`
- `clearSelection(): void`
- `copySelection(): boolean`
- `selectAll(): void`
- `select(col: number, row: number, length: number): void`
- `selectLines(start: number, end: number): void`
- `getSelectionPosition(): IBufferRange | undefined`

**Focus:**
- `focus(): void`
- `blur(): void`

**Addons:**
- `loadAddon(addon: ITerminalAddon): void`

**Resize:**
- `resize(cols: number, rows: number): void`

### 10.3 Events

```typescript
term.onData((data: string) => {})           // User input (keyboard, paste)
term.onResize((size: {cols, rows}) => {})    // Terminal resized
term.onBell(() => {})                        // BEL character received
term.onKey((e: IKeyEvent) => {})             // Key pressed
term.onTitleChange((title: string) => {})    // OSC 0/1/2 title change
term.onScroll((ydisp: number) => {})         // Viewport scrolled
term.onSelectionChange(() => {})             // Selection changed
term.onCursorMove(() => {})                  // Cursor position changed
term.onRender((range: {start, end}) => {})   // Rows rendered
```

All events return `IDisposable` — call `.dispose()` to unsubscribe.

### 10.4 Terminal Options

```typescript
interface ITerminalOptions {
  cols?: number;                // Default: 80
  rows?: number;                // Default: 24
  fontSize?: number;            // Default: 15
  fontFamily?: string;          // Default: 'monospace'
  cursorStyle?: 'block' | 'underline' | 'bar';  // Default: 'block'
  cursorBlink?: boolean;        // Default: false
  scrollback?: number;          // Default: 10000
  theme?: ITheme;               // See below
  smoothScrollDuration?: number;// Default: 100 (ms, 0 = instant)
  convertEol?: boolean;         // Default: false
  disableStdin?: boolean;       // Default: false
}
```

### 10.5 Theme

```typescript
interface ITheme {
  foreground?: string;          // Default: '#d4d4d4'
  background?: string;          // Default: '#1e1e1e'
  cursor?: string;              // Default: '#ffffff'
  cursorAccent?: string;        // Default: '#1e1e1e'
  selectionBackground?: string; // Default: '#d4d4d4'
  selectionForeground?: string; // Default: '#1e1e1e'
  // 16 ANSI colors:
  black?: string;       red?: string;        green?: string;      yellow?: string;
  blue?: string;        magenta?: string;    cyan?: string;       white?: string;
  brightBlack?: string; brightRed?: string;  brightGreen?: string;brightYellow?: string;
  brightBlue?: string;  brightMagenta?: string; brightCyan?: string; brightWhite?: string;
}
```

---

## 11. Addon System

Addons extend terminal functionality. They follow the xterm.js addon pattern:

```typescript
interface ITerminalAddon {
  activate(terminal: Terminal): void;
  dispose(): void;
}
```

### Built-in: FitAddon

Automatically calculates the correct `cols` and `rows` to fill a container element:

```typescript
import { FitAddon } from 'ghostty-web';

const fitAddon = new FitAddon();
term.loadAddon(fitAddon);
term.open(container);

fitAddon.fit();                    // Calculate and apply dimensions
fitAddon.observeResize();          // Auto-fit on container resize (ResizeObserver)
fitAddon.proposeDimensions();      // Get dimensions without applying
```

### Creating Custom Addons

```typescript
class MyAddon implements ITerminalAddon {
  private terminal?: Terminal;

  activate(terminal: Terminal): void {
    this.terminal = terminal;
    // Set up your addon (subscribe to events, etc.)
  }

  dispose(): void {
    // Clean up
  }
}

term.loadAddon(new MyAddon());
```

---

## 12. Testing

### 12.1 Running Tests

```bash
bun test                              # All tests (~95)
bun test lib/terminal.test.ts         # Specific file
bun test -t "test name pattern"       # Pattern match
```

### 12.2 Test Architecture

- **Runner:** Bun's built-in test runner
- **DOM emulation:** Happy DOM (preloaded via `bunfig.toml`)
- **Canvas mocking:** Happy DOM provides no-op canvas context methods
- **WASM:** Each test creates a real WASM terminal instance for accurate behavior
- **Test helpers:** `createIsolatedTerminal()` in `lib/test-helpers.ts`

### 12.3 Test Files

| File | Coverage Area |
|------|---------------|
| `terminal.test.ts` | Terminal class, events, buffer API, lifecycle |
| `renderer.test.ts` | Canvas rendering, font metrics |
| `input-handler.test.ts` | Key mapping, modifiers, encoding |
| `selection-manager.test.ts` | Selection, clipboard, drag |
| `buffer.test.ts` | Buffer API, line/cell access |
| `scrolling.test.ts` | Scroll behavior, viewport |
| `addons/fit.test.ts` | FitAddon resize logic |
| `url-detection.test.ts` | URL pattern detection |

### 12.4 Writing Tests

```typescript
import { describe, test, expect } from 'bun:test';

describe('MyFeature', () => {
  test('should work', async () => {
    const term = new Terminal({ cols: 80, rows: 24 });
    const container = document.createElement('div');
    await term.open(container);

    term.write('test data\r\n');

    // Access WASM state directly
    const cursor = term.wasmTerm!.getCursor();
    expect(cursor.y).toBe(1);

    // Always clean up
    term.dispose();
  });
});
```

---

## 13. Build System

### 13.1 Build Commands

```bash
bun run build              # Full build: clean → WASM → lib → copy WASM
bun run build:wasm         # Compile Ghostty to WASM (requires Zig 0.15.2)
bun run build:lib          # Bundle TypeScript with Vite
bun run dev                # Vite dev server on port 8000
```

### 13.2 Build Pipeline

```
Source (lib/*.ts) + Ghostty submodule (ghostty/)
    │
    ├─[Zig 0.15.2]─→ ghostty-vt.wasm (max 512 KB enforced by CI)
    │
    └─[Vite]─→ dist/
                ├── ghostty-web.js        (ES module)
                ├── ghostty-web.umd.cjs   (CommonJS/UMD)
                ├── index.d.ts            (TypeScript declarations)
                └── ghostty-vt.wasm       (copied from root)
```

### 13.3 NPM Package

Published as `ghostty-web` on npm:
- **Exports:** ESM (`import`) and CJS (`require`) with types
- **WASM:** Included in the package, exported as `ghostty-web/ghostty-vt.wasm`
- **Demo:** Published separately as `@ghostty-web/demo`

### 13.4 CI Pipeline (`.github/workflows/ci.yml`)

On every push/PR:
1. `fmt` — Prettier check
2. `lint` — Biome check
3. `typecheck` — TypeScript strict check
4. `test` — Bun test suite
5. `build` — Full build with WASM size check (max 512 KB)

---

## 14. Development Workflow

### 14.1 First-Time Setup

```bash
# Install Bun (if not installed)
curl -fsSL https://bun.sh/install | bash

# Install Zig 0.15.2 (only needed if rebuilding WASM)
# See: https://ziglang.org/download/

# Or use Nix:
nix develop

# Install dependencies
bun install
```

### 14.2 Daily Development

```bash
# Start dev server with hot reload
bun run dev
# Open http://localhost:8000/demo/ (needs PTY server for shell)
# Open http://localhost:8000/demo/colors-demo.html (standalone)

# Run tests
bun test

# Before committing — run ALL checks
bun run fmt && bun run lint && bun run typecheck && bun test && bun run build
```

### 14.3 Running the Demo

The interactive demo requires a PTY server:

```bash
# Option A: Using the demo CLI
bun run demo          # Starts HTTP + WebSocket + PTY on port 8080

# Option B: Dev mode (Vite + separate PTY server)
bun run demo:dev      # Starts everything in dev mode
```

### 14.4 Debugging

**Browser DevTools:**
```javascript
// Access terminal instance (if exposed)
term.write('Hello!\r\n');
term.wasmTerm.getCursor();              // WASM cursor state
term.wasmTerm.getLine(0);              // Raw cell data for row 0
term.wasmTerm.isAlternateScreen();     // Check screen mode
```

**Common debugging areas:**
- Rendering glitches → `renderer.ts` dirty tracking
- Input not working → `input-handler.ts` key mappings
- Selection broken → `selection-manager.ts` mouse handlers
- WASM crashes → Check memory buffer validity (buffers detach when memory grows)

---

## 15. Critical Gotchas

### WASM Memory Buffer Invalidation

When WASM memory grows, all existing `ArrayBuffer` references become detached:

```typescript
// WRONG — buffer may become invalid after memory growth
const buffer = this.memory.buffer;
// ... WASM allocates more memory ...
const view = new Uint8Array(buffer); // May throw!

// CORRECT — get fresh buffer reference each time
const view = new Uint8Array(this.memory.buffer, ptr, size);
```

### Must Call `init()` Before Creating Terminals

```typescript
// WRONG
const term = new Terminal(); // Throws: "ghostty-web not initialized"

// CORRECT
await init();
const term = new Terminal();
```

### Vite Dev Server Required for Demo

Demos import TypeScript directly (`from './lib/terminal.ts'`), which requires Vite's transpilation. A plain HTTP server won't work.

### WASM Binary is Committed

`ghostty-vt.wasm` (404 KB) is committed to the repo. No need to rebuild unless updating the Ghostty version. Rebuild requires Zig 0.15.2.

### FitAddon Required for Responsive Layout

After `open()`, the terminal renders at its configured cols/rows. If you want it to fill its container, you must use `FitAddon`:

```typescript
const fitAddon = new FitAddon();
term.loadAddon(fitAddon);
term.open(container);
fitAddon.fit(); // Calculate and apply correct dimensions
```

### Test Runner May Hang

`bun test` may hang after completion (known Bun issue). Tests pass before the hang — use Ctrl+C to exit.

---

## Appendix: Key File Reference

| File | Lines | What to Read It For |
|------|-------|---------------------|
| `lib/terminal.ts` | ~2000 | Public API, event wiring, render loop, lifecycle |
| `lib/ghostty.ts` | 883 | WASM loading, memory management, cell parsing, RenderState |
| `lib/renderer.ts` | 1001 | Canvas rendering, font metrics, two-pass approach, styling |
| `lib/input-handler.ts` | 438 | Key mapping, mouse tracking, IME, clipboard |
| `lib/selection-manager.ts` | 442 | Mouse selection, word selection, auto-scroll |
| `lib/types.ts` | 454 | WASM ABI types, CellFlags, Key enum, GhosttyCell struct |
| `lib/interfaces.ts` | ~200 | xterm.js-compatible TypeScript interfaces |
| `lib/buffer.ts` | ~200 | Buffer/line/cell wrapper for WASM state |
| `lib/addons/fit.ts` | 240 | Auto-sizing logic, ResizeObserver |
| `demo/index.html` | 245 | Complete integration example (WebSocket + terminal) |
| `demo/bin/demo.js` | ~300 | WebSocket PTY server reference implementation |
