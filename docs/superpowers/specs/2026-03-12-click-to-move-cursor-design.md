# Click-to-Move-Cursor in Shell Prompts

**Date:** 2026-03-12
**Status:** Approved
**Scope:** Phase 1 — `click_events=1` mechanism only

---

## Overview

Add support for tapping the terminal screen to reposition the shell's editing cursor within a prompt. When a shell advertises `click_events=1` via OSC 133, Blink sends an SGR mouse event on tap, and the shell moves its own cursor.

This is Phase 1 of two phases:
- **Phase 1 (this spec):** `click_events=1` — shell-driven cursor movement (Fish 4.1+, Nushell 0.111+)
- **Phase 2 (future):** `cl=line` — terminal-driven arrow key synthesis (Bash, Zsh)

## Background: OSC 133 Semantic Prompts

Shells mark regions of terminal output using OSC 133 escape sequences:

```
ESC ] 133 ; A [; key=val;...] BEL   — Prompt start
ESC ] 133 ; P [; key=val;...] BEL   — Prompt line (redraw, no fresh line)
ESC ] 133 ; B BEL                    — End of prompt, start of input area
ESC ] 133 ; C BEL                    — Command executed (input ended)
ESC ] 133 ; D [; exit_code] BEL     — Command finished (output ended)
```

The `A` marker can carry options including:
- `click_events=1` — shell handles raw SGR mouse events in the prompt
- `cl=line|m|v|w` — terminal should synthesize arrow keys (Phase 2)

Priority rule: `click_events=1` takes priority over `cl` if both present. `click_events=0` explicitly falls back to `cl`.

## Assumptions

- Shells already emit OSC 133 sequences (Fish 4.1+, Nushell 0.111+, oh-my-zsh, starship, etc.)
- No Blink-side shell integration scripts needed
- No user-facing settings toggle — feature is a no-op if the shell doesn't advertise support

## Architecture

All changes are in JavaScript, leveraging hterm's existing OSC dispatch mechanism and Blink's existing `sendString` path for writing data back to the shell.

### Data Flow

```
Shell emits OSC 133;A;click_events=1 BEL
  -> hterm VT parser dispatches to hterm.VT.OSC[133]
  -> _promptClickState updated: mode='click_events', phase='prompt'

Shell emits OSC 133;B BEL
  -> _promptClickState updated: phase='input', clickEventsActive=true

User taps terminal screen
  -> iOS gesture -> WKWebViewGesturesInteraction._on1fTap()
  -> evaluateJavaScript("term_reportMouseClick(x, y, 1)")
  -> term_reportMouseClick() checks preconditions:
     1. _promptClickState.clickEventsActive === true
     2. No active text selection
     3. hterm mouse reporting is disabled (no vim/htop)
  -> All pass: t.io.sendString("\x1b[<0;col;rowM")
  -> interOp 'sendString' -> TermView -> TermDevice.write() -> shell stdin
  -> Shell receives SGR mouse event, repositions cursor

Shell emits OSC 133;C BEL (user ran a command)
  -> _promptClickState updated: phase='output', clickEventsActive=false
  -> Taps revert to normal behavior
```

### No Native Code Changes

The `sendString` path already exists:
- JS: `t.io.sendString(str)` -> `_postMessage('sendString', {string})`
- Native: `TermView` receives `interOp` message -> `TermDevice.viewSendString:` -> `TermDevice.write:`
- Data reaches the shell via the input pipe

## Detailed Design

### 1. State Object (`hterm_all.patches.js`)

Declared at global scope with `var` in `hterm_all.patches.js`. Accessed as a global from `term.js` — both files share the same WKWebView JS context. Do not wrap in an IIFE or use block-scoped `let`/`const` inside a block.

```javascript
var _promptClickState = {
  mode: null,              // 'click_events' | 'cl' | null
  phase: null,             // 'prompt' | 'input' | 'output' | null
  clickEventsActive: false // composite: mode === 'click_events' && phase === 'input'
};
```

### 2. OSC 133 Handler (`hterm_all.patches.js`)

Register `hterm.VT.OSC[133]` using hterm's standard OSC dispatch pattern. The handler receives the full argument string after `133;` as `e.args[0]`. For example, `ESC]133;A;click_events=1BEL` delivers `e.args[0] = "A;click_events=1"`. Note: `this` inside the handler is the VT instance (`this.terminal` is the Terminal), but Phase 1 only writes to the global state object.

Parse logic:
1. Split `e.args[0]` on `;` to get subcommand letter and key=value pairs (e.g. `["A", "click_events=1"]`)
2. Switch on subcommand:
   - **A**: Parse options. Set `mode` based on `click_events` and `cl` values (with priority rule). Set `phase = 'prompt'`.
   - **P**: Like A but for redraws. Set `phase = 'prompt'`. If P carries options, update `mode` using the same priority rule as A. If P carries no options, preserve the existing `mode` value unchanged (unlike A, where no options resets `mode` to `null`).
   - **B**: Set `phase = 'input'`. Update `clickEventsActive = (mode === 'click_events')`.
   - **C**: Set `phase = 'output'`. Set `clickEventsActive = false`.
   - **D**: Set `phase = 'output'`. Set `clickEventsActive = false`. Any extra parameters (exit code) are ignored.

Priority rule for A/P options:
- If `click_events=1` present: `mode = 'click_events'` (regardless of `cl`)
- If `click_events=0` and `cl` present: `mode = 'cl'`
- If only `cl` present (no `click_events`): `mode = 'cl'`
- If neither present: `mode = null`

### 3. Terminal Reset Hook (`hterm_all.patches.js`)

Wrap `hterm.Terminal.prototype.reset` to clear `_promptClickState` when the terminal resets (new session, `reset` command):

```javascript
var _originalReset = hterm.Terminal.prototype.reset;
hterm.Terminal.prototype.reset = function() {
  _promptClickState.mode = null;
  _promptClickState.phase = null;
  _promptClickState.clickEventsActive = false;
  _originalReset.call(this);
};
```

### 4. Tap Handler Modification (`term.js`)

Modify `term_reportMouseClick()` to check for click-to-move before existing behavior:

```javascript
function term_reportMouseClick(x, y, buttons, display) {
  if (!t.prompt) {
    return;
  }

  var event = new MouseEvent(name, {buttons});
  _setTermCoordinates(event, x, y);

  // Click-to-move: if shell advertises click_events and we're in the input area
  if (_promptClickState.clickEventsActive
      && t.vt.mouseReport === t.vt.MOUSE_REPORT_DISABLED
      && (!document.getSelection() || document.getSelection().type !== 'Range')) {
    // Send SGR mouse press event (button 0, 1-based coords)
    t.io.sendString('\x1b[<0;' + event.terminalColumn + ';' + event.terminalRow + 'M');
    if (display) {
      term_displayInput("\u{1F446}", display);
    }
    return;
  }

  // Existing behavior
  if (!t.prompt.processMouseClick(event)) {
    term_reportMouseEvent('mousedown', x, y, 1);
    term_reportMouseEvent('mouseup', x, y, 1);
  }

  if (display) {
    term_displayInput("\u{1F446}", display);
  }
}
```

### 5. Precondition Summary

| Check | How | Why |
|-------|-----|-----|
| Shell supports click_events | `_promptClickState.clickEventsActive` | No-op if shell didn't advertise |
| No mouse-aware app running | `t.vt.mouseReport === MOUSE_REPORT_DISABLED` | Don't intercept vim/htop mouse events |
| No active text selection | `document.getSelection().type !== 'Range'` | Let selection complete normally |

Checks NOT needed:
- **Primary vs alternate screen**: If a full-screen app is active, it won't have emitted OSC 133 (clickEventsActive is false), or it enabled mouse reporting (caught by check #2)
- **Click position bounds**: Shell is responsible for bounds-checking in click_events mode
- **Scrollback clicks**: Tapping above the current prompt in scrollback sends viewport coordinates that the shell will likely ignore or misinterpret. This is acceptable for Phase 1 — the shell is the bounds-checker in `click_events` mode

**Note on OSC terminators:** OSC 133 sequences may be terminated by BEL (`\x07`) or ST (`ESC \`). hterm's parser handles both; no special handling needed in the OSC 133 handler.

## Files Changed

| File | Change | Lines |
|------|--------|-------|
| `Resources/hterm_all.patches.js` | Add `_promptClickState`, OSC 133 handler, reset hook | ~30 |
| `Resources/term.js` | Modify `term_reportMouseClick()` with preconditions and SGR send | ~15 |

No new files. No native code changes. No settings changes.

## Testing

### XCTest: `BlinkTests/ClickToMoveTests.swift`

Use WKWebView to load the terminal, inject OSC 133 sequences via `evaluateJavaScript("term_write(...)")`, and verify state via `evaluateJavaScript("_promptClickState")`.

**State tracking tests:**
- `\x1b]133;A;click_events=1\x07` -> mode is `'click_events'`, phase is `'prompt'`
- `\x1b]133;B\x07` -> phase is `'input'`, clickEventsActive is `true`
- `\x1b]133;C\x07` -> clickEventsActive is `false`
- `\x1b]133;D;0\x07` -> phase is `'output'`
- `\x1b]133;A\x07` (no options) -> mode is `null`
- `\x1b]133;A;click_events=0;cl=line\x07` -> mode is `'cl'`

**Priority rule test:**
- `\x1b]133;A;click_events=1;cl=line\x07` -> mode is `'click_events'`

**Reset test:**
- Set state via OSC 133;A, then `term_reset()` -> state cleared

### Manual Testing Checklist

- [ ] SSH to host running Fish 4.1+ (native `click_events=1`)
- [ ] Type some text at prompt, tap in the middle -> cursor moves there
- [ ] Tap at beginning of input -> cursor moves to start
- [ ] Tap past end of input -> shell handles gracefully
- [ ] Run vim, tap in terminal -> normal vim mouse behavior (no interference)
- [ ] Run `cat` or other non-prompt program -> taps don't send SGR events
- [ ] Select text by long-press, then tap -> selection clears, no cursor jump
- [ ] Verify with `cat -v` that `ESC[<0;X;YM` is sent on tap at prompt
- [ ] New SSH session after previous one -> state resets cleanly

### Development Aid

Expose `_promptClickState` on `window` during development for inspection via Safari Web Inspector. Remove or gate behind a debug flag before shipping.

## Future: Phase 2 (`cl=line`)

The OSC 133 handler in this spec already parses and stores `cl=line` in the state object. Phase 2 would add:

1. **Per-cell semantic content tagging** — Patch hterm to tag DOM nodes as `prompt`/`input`/`output` based on OSC 133 phase transitions
2. **Arrow key count algorithm** — Count `input`-tagged cells between cursor position and click position, handling soft-wrapped lines
3. **DECCKM mode check** — Use `ESC O D`/`ESC O C` (application mode) or `ESC [ D`/`ESC [ C` (normal mode) for arrow keys
4. **Arrow key synthesis** — Send calculated number of left/right arrow sequences via `t.io.sendString()`

This is substantially more complex because it requires tracking semantic content per cell within hterm's DOM, which Phase 1 does not need.
