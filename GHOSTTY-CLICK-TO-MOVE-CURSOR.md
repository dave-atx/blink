# Click-to-Move-Cursor in Shell Prompts

Detailed documentation of how Ghostty 1.3.0 implements clicking in a shell prompt
to reposition the cursor, intended as a porting guide for other terminal emulators.

**IMPORTANT:** This document covers [Ghostty](https://github.com/ghostty-org/ghostty) and not the codebase in this directory.

## Overview

When a user clicks within a shell prompt's input area, the terminal moves the
editing cursor to that position — similar to clicking in a text field. This
requires cooperation between the terminal emulator, the shell, and a protocol
for communicating prompt boundaries and click capabilities.

Two mechanisms exist, and a terminal should support both:

| Mechanism | Who moves the cursor? | Protocol | Shells |
|---|---|---|---|
| **`click_events=1`** | The shell | SGR mouse report sent to shell | Fish 4.1+, Nushell 0.111+ |
| **`cl=line`** | The terminal | Terminal synthesizes arrow key presses | Bash, Zsh (via shell integration) |

## Prerequisites: OSC 133 Semantic Prompts

Both mechanisms depend on **OSC 133** (Semantic Prompts), a protocol where the
shell marks regions of terminal output as prompt, input, or command output. The
terminal uses these markers to know *where* the prompt is and *what area is
editable*.

### OSC 133 Marker Sequence

A typical prompt lifecycle emits these sequences:

```
ESC ] 133 ; A [; options] BEL    — Prompt start (fresh line)
ESC ] 133 ; P [; options] BEL    — Prompt line (no fresh line; used in PS1 redraws)
ESC ] 133 ; B BEL                — End of prompt, start of INPUT area
ESC ] 133 ; C BEL                — User executed a command (input ended)
ESC ] 133 ; D [; exit_code] BEL  — Command finished (output ended)
```

The **A** and **B** markers are critical for click-to-move:

- **A** (with options): Declares the prompt start and advertises click support.
- **B**: Marks the boundary between prompt decoration and the editable input area.
  Cells after B are tagged `semantic_content = input`; cells before it are
  `prompt`. Only `input` cells participate in click-to-move calculations.

### Options on OSC 133;A

The shell communicates its click capabilities via semicolon-delimited `key=value`
options on the `133;A` sequence:

| Option | Values | Meaning |
|---|---|---|
| `click_events` | `0` or `1` | Shell can handle raw SGR mouse events in the prompt |
| `cl` | `line`, `m`, `v`, `w` | Terminal should synthesize arrow keys (see below) |
| `redraw` | `0`, `1`, `last` | Whether shell can redraw the prompt |
| `aid` | string | Application ID (for matching command start/end) |

**Priority rule:** If both `click_events=1` and `cl=...` are present,
`click_events` takes priority. If `click_events=0` is explicitly set, fall back
to `cl`.

### Semantic Content Tagging

Each cell on the screen carries a `semantic_content` tag: `output`, `input`,
or `prompt`. This is set by the terminal as it processes OSC 133 markers:

- After `133;A` or `133;P`: new cells are tagged `prompt`
- After `133;B`: new cells are tagged `input`
- After `133;C`: new cells are tagged `output`

The click-to-move logic only counts `input` cells when calculating arrow key
movements, because the shell's left/right arrow keys skip over prompt
decorations — they only traverse user-editable positions.

## Mechanism 1: `click_events=1` (Shell-Driven)

### How it works

1. Shell emits `ESC]133;A;click_events=1BEL` at prompt start.
2. Terminal records that the current prompt supports click events.
3. User clicks within the prompt area.
4. Terminal sends an **SGR mouse press event** to the shell:
   ```
   ESC [ < 0 ; X ; Y M
   ```
   Where X and Y are 1-based viewport column and row coordinates, and `0` is
   the button number (left click).
5. The shell receives this mouse event and repositions its cursor accordingly.

### Terminal-side implementation

In Ghostty, this is handled in `src/Surface.zig:maybePromptClick()` (line 4340):

```zig
.click_events => {
    var data: termio.Message.WriteReq.Small.Array = undefined;
    const resp = try std.fmt.bufPrint(
        &data,
        "\x1B[<0;{d};{d}M",
        .{ pos_vp.x + 1, pos_vp.y + 1 },
    );
    self.queueIo(.{ .write_small = .{
        .data = data,
        .len = @intCast(resp.len),
    } }, .locked);
},
```

### Shell-side implementation

The shell must:
1. Advertise `click_events=1` in its `133;A` sequence.
2. Parse incoming SGR mouse events (`ESC[<0;X;YM`) during prompt editing.
3. Map the (X, Y) coordinate to a position within the input buffer.
4. Move the editing cursor to that position.

Fish 4.1+ does this natively — no shell integration script needed beyond
advertising the capability.

## Mechanism 2: `cl=line` (Terminal-Driven)

### How it works

1. Shell emits `ESC]133;A;cl=lineBEL` at prompt start.
2. Shell emits `ESC]133;BBEL` at the start of the editable input area.
3. Terminal records that this prompt uses `cl` mode and tracks which cells are
   `input` vs `prompt`.
4. User clicks within the prompt area.
5. Terminal calculates how many **input cells** are between the current cursor
   position and the click position.
6. Terminal synthesizes that many **left-arrow or right-arrow key sequences**
   and writes them to the shell's input.

### Arrow key sequences

The terminal must respect the cursor keys mode (DECCKM / mode 1):

| Mode | Left Arrow | Right Arrow |
|---|---|---|
| Normal (reset) | `ESC [ D` | `ESC [ C` |
| Application (set) | `ESC O D` | `ESC O C` |

### Movement calculation algorithm

The key insight: **only count `input` cells**, not `prompt` cells. The shell's
left/right arrow keys skip over prompt decorations — they only traverse
user-editable positions.

In Ghostty, this is implemented in `src/terminal/Screen.zig:promptClickLine()`
(line 2995). Here is the algorithm in pseudocode:

```
function calculate_move(cursor_pin, click_pin, screen):
    # Cursor must be in an input area
    if cursor.semantic_content != INPUT: return (0, 0)

    if cursor_pin == click_pin: return (0, 0)

    if cursor_pin.before(click_pin):
        # ---- Moving RIGHT: count input cells from cursor to click ----
        count = 0
        for each row from cursor_pin to click_pin (going right/down):
            # On non-cursor rows, verify we're still in a prompt continuation
            if row != cursor_row AND row.semantic_prompt != PROMPT_CONTINUATION:
                break  # Left the prompt area

            # Determine start column for counting
            if row == cursor_row:
                start_x = cursor_x + 1   # Start after the cursor
            else:
                start_x = first column where cell.semantic_content == INPUT
                # (Some shells indent input on continuation lines)

            for each cell in row[start_x..]:
                if cell.semantic_content != INPUT: continue  # skip non-input
                count += 1
                if cell_position == click_pin: return (left=0, right=count)

            if row is NOT soft-wrapped:
                # Click is past end of input — allow moving to the empty
                # position at the end (matching typical editor behavior)
                if cursor.cell.semantic_content == INPUT: count += 1
                break

        return (left=0, right=count)

    else:
        # ---- Moving LEFT: count input cells from cursor backward to click ----
        count = 0
        for each row from cursor_pin backwards to click_pin:
            end_x = cursor_x  if cursor_row  else  row.width

            for x from (end_x - 1) down to 0:
                if row[x].semantic_content != INPUT: continue
                count += 1
                if (row, x) == click_pin: return (left=count, right=0)

            if row is NOT a wrap continuation: break

        return (left=count, right=0)
```

### Soft-wrapped lines

Soft-wrapped rows are a single logical line to the shell. The algorithm follows
soft-wrap continuations when counting cells. If a row is not soft-wrapped, the
algorithm stops — `cl=line` mode only handles single-line input by definition.

### `cl` option values

The `cl` parameter supports four modes of increasing sophistication. Currently
Ghostty treats all of them with line-based navigation, but a full implementation
would differentiate:

| Value | Name | Description |
|---|---|---|
| `line` | Single line | Left/right arrows within one input line |
| `m` | Multiple | Left/right arrows across multiple lines in the same group |
| `v` | Conservative vertical | Up/down arrows between lines; move cursor to column 0 first, then up/down, then right to target column |
| `w` | Smart vertical | Like `v` but the editor handles "smart" vertical movement (cursor remembers target column across short lines) |

### Terminal-side implementation

In Ghostty (`src/Surface.zig:maybePromptClick()`, line 4363):

```zig
.cl => {
    const left_arrow = if (t.modes.get(.cursor_keys)) "\x1bOD" else "\x1b[D";
    const right_arrow = if (t.modes.get(.cursor_keys)) "\x1bOC" else "\x1b[C";

    const move = screen.promptClickMove(click_pin);
    for (0..move.left) |_| {
        self.queueIo(.{ .write_stable = left_arrow }, .locked);
    }
    for (0..move.right) |_| {
        self.queueIo(.{ .write_stable = right_arrow }, .locked);
    }
},
```

## Precondition Checks (Both Mechanisms)

Before processing any prompt click, the terminal must verify all of the
following (see `src/Surface.zig:maybePromptClick()`, line 4269):

1. **Click mode is active** — The screen's current click mode is not `none`
   (a shell has advertised click support via OSC 133;A).

2. **Feature is enabled** — A user-facing config option (`cursor-click-to-move`,
   default `true`) allows disabling the feature.

3. **Cursor is at a prompt** — The shell is not currently executing a command.
   Determined by checking the cursor's semantic content is `input` or `prompt`
   (not `output`) and we're on the primary screen (not alternate).
   See `src/terminal/Terminal.zig:cursorIsAtPrompt()` (line 1329).

4. **No active selection** — If the user is drag-selecting text, the mouse
   release completes the selection instead of moving the cursor.

5. **Click is not before the prompt** — Clicks above/before the prompt start
   pin are ignored. Clicks *after* the prompt (below the input area) are
   allowed — the shell is responsible for bounds-checking in `click_events`
   mode. This matches Kitty's behavior.

## Shell Integration Scripts

Each shell needs integration that emits the correct OSC 133 sequences. Here is
what Ghostty's bundled shell integrations emit:

### Bash (`src/shell-integration/bash/ghostty.bash`)

```bash
# In precmd (before each prompt), emit 133;A with cl=line:
builtin printf "\e]133;A;redraw=last;cl=line;aid=%s\a" "$BASHPID"

# In PS1 (wrapping the prompt content):
PS1='\[\e]133;P;k=i\a\]'$PS1'\[\e]133;B\a\]'
#     ^^^^^^^^^^^^^^^^^^^^          ^^^^^^^^^^^
#     Prompt line (no fresh-line)   Input area starts here
```

Key points:
- `133;A` with `cl=line` is emitted once via `printf` before the prompt.
- `133;P` (not `133;A`) is used inside PS1 to avoid fresh-line on readline
  redraws (vi mode switches, Ctrl-L).
- `133;B` marks where the user's editable input begins.

### Zsh (`src/shell-integration/zsh/ghostty-integration`)

```zsh
# Prompt start marker with cl=line:
local mark1=$'%{\e]133;A;cl=line\a%}'
local markB=$'%{\e]133;B\a%}'

# Applied to PS1:
PS1=${mark1}${PS1}${markB}

# Fallback for when PS1 doesn't contain marks (plugin interference).
# Emitted at zle line-init:
print -nu $fd '\e]133;P;k=i\a\e]133;B\a'
```

Key points:
- Uses `%{...%}` to wrap escape sequences (zsh prompt escaping).
- Has fallback logic at `zle_line_init` to re-emit markers if another plugin
  overwrites PS1. This handles themes like oh-my-posh that regenerate PS1.
- The `133;B` at line-init is specifically noted as "needed for click-to-move."

### Fish (`src/shell-integration/fish/vendor_conf.d/ghostty-shell-integration.fish`)

```fish
# Version detection enables click_events for Fish >= 4.1:
if test "$fish_major" -gt 4; or test "$fish_major" -eq 4 -a "$fish_minor" -ge 1
    set -g __ghostty_prompt_start_mark "\e]133;A;click_events=1\a"
else
    set -g __ghostty_prompt_start_mark "\e]133;A\a"
end
```

Fish 4.1+ handles click events natively — the terminal just needs to send the
SGR mouse event and Fish does the rest. No `cl=line` arrow synthesis needed.

## Data Flow Diagram

```
┌─────────────┐     OSC 133;A;cl=line        ┌──────────────┐
│             │  ◄──── or ────────────────    │              │
│  Terminal   │     OSC 133;A;click_events=1  │    Shell     │
│  Emulator   │                               │  (bash/zsh/  │
│             │     OSC 133;B                 │   fish/etc)  │
│             │  ◄────────────────────────    │              │
│             │                               │              │
│  User clicks│                               │              │
│  in prompt  │                               │              │
│      │      │                               │              │
│      ▼      │                               │              │
│  [Precondition                              │              │
│   checks]   │                               │              │
│      │      │                               │              │
│      ├──────┤  click_events mode:           │              │
│      │  ──────► ESC[<0;X;YM ──────────────► │ Shell moves  │
│      │      │  (SGR mouse event)            │ its cursor   │
│      │      │                               │              │
│      ├──────┤  cl=line mode:                │              │
│      │  ──────► ESC[D ESC[D ESC[C ... ────► │ Shell sees   │
│      │      │  (arrow key sequences)        │ arrow keys   │
│             │                               │              │
└─────────────┘                               └──────────────┘
```

## Key Source Files in Ghostty

| File | Role |
|---|---|
| `src/terminal/osc/parsers/semantic_prompt.zig` | Parses OSC 133 options including `click_events` and `cl` |
| `src/terminal/Terminal.zig` | Processes OSC 133 commands, sets click mode, implements `cursorIsAtPrompt()` |
| `src/terminal/Screen.zig` | Tracks semantic content per cell, calculates arrow key counts (`promptClickMove`, `promptClickLine`) |
| `src/Surface.zig` | Entry point for mouse handling, dispatches to click_events or cl handler (`maybePromptClick`) |
| `src/config/Config.zig` | `cursor-click-to-move` config option |
| `src/shell-integration/bash/ghostty.bash` | Bash shell integration emitting `cl=line` |
| `src/shell-integration/zsh/ghostty-integration` | Zsh shell integration emitting `cl=line` |
| `src/shell-integration/fish/vendor_conf.d/ghostty-shell-integration.fish` | Fish integration emitting `click_events=1` |

## Porting Checklist

To add click-to-move-cursor to another terminal emulator:

### 1. Implement OSC 133 parsing

- Parse `ESC]133;X[;options]BEL` where X is A, B, C, D, P, etc.
- Parse semicolon-delimited `key=value` options from the options string.
- Track `click_events` (boolean) and `cl` (enum: line/m/v/w) options.

### 2. Track semantic content per cell

- Each cell needs a semantic content tag: `output`, `input`, or `prompt`.
- When processing `133;A` or `133;P`, set cursor's semantic content to `prompt`.
- When processing `133;B`, set cursor's semantic content to `input`.
- When processing `133;C`, set cursor's semantic content to `output`.
- Newly written cells inherit the cursor's current semantic content tag.

### 3. Track prompt click mode per screen

- Store a screen-level click mode: `none`, `click_events`, or `cl(variant)`.
- Set it when processing `133;A` options.
- `click_events=1` takes priority over `cl` if both are present.

### 4. Detect if cursor is at a prompt

- Check that you're on the primary screen (not alternate/fullscreen apps).
- Check that the cursor's semantic content is `input` or `prompt` (not `output`).
- Optionally check the row's semantic prompt type.

### 5. Handle mouse release in the prompt area

- On mouse button release (not press), check all preconditions.
- Find the prompt start pin by searching backwards from the cursor.
- Reject clicks before the prompt start.
- Dispatch to click_events or cl handler based on stored mode.

### 6. Implement click_events handler

- Format and send `ESC[<0;X;YM` (SGR mouse press, button 0, 1-based coords).
- That's it — the shell handles cursor movement.

### 7. Implement cl handler

- Count only `input` cells between cursor and click position.
- Handle soft-wrapped rows (they're one logical line to the shell).
- Handle prompt continuation rows (skip non-input cells at line start).
- Respect DECCKM mode for arrow key format.
- Send the calculated number of left/right arrow sequences.

### 8. Ship shell integration

- Bundle shell integration scripts that emit the correct OSC 133 sequences.
- For Bash/Zsh: use `cl=line` since the terminal drives cursor movement.
- For Fish 4.1+: use `click_events=1` since the shell drives cursor movement.
- Ensure `133;B` is correctly emitted at the input boundary.

### 9. Add a configuration option

- Provide a user-facing toggle (e.g., `cursor-click-to-move`, default true)
  to disable the feature if desired.

## References

- [OSC 133 Semantic Prompts Specification](https://gitlab.freedesktop.org/Per_Bothner/specifications/blob/master/proposals/semantic-prompts.md)
- [Kitty Shell Integration — Notes for Shell Developers](https://sw.kovidgoyal.net/kitty/shell-integration/#notes-for-shell-developers)
- [Ghostty 1.3.0 Release Notes](https://ghostty.org/docs/install/release-notes/1-3-0)
