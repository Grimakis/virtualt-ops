---
name: virtualt-ops
description: Use when driving the Virtual T (virtualt-socket) emulator to run interactive programs, send keys reliably, read screens, and recover from input or state sync issues. Covers load/run workflows, INKEY vs INPUT handling, display polling, and common recovery patterns in Virtual T sessions.
---

# Virtual T Ops

## Overview
Run Virtual T workflows reliably by sequencing load/run, reading screen state, and matching input style to the program (INPUT vs INKEY).

## Quick Start
1. Prefer tokenized BASIC files (.BA) when memory is tight or .DO fails with OM.
2. Use `run_basic_program` for a clean cold boot + load + run.
3. After each input, call `get_display` to confirm the next prompt.

## Interaction Patterns

### INPUT vs INKEY (critical)
- **INPUT prompts** require a value **and** Enter. Example: `1 enter` or `ALICE enter`.
- **INKEY loops** require **only the key** (no Enter). Example: `1` or `y`.
- If you see `?Redo from start` after entering data, you likely sent an unexpected key or included quotes.

### Avoid quoting inputs
- Sending `"1"` or `"N"` will literally type quotes into the input, which breaks numeric INPUT.
- Use plain tokens unless the program expects literal quotes.

### Repeated key increments
- Some UIs use INKEY for step-based adjustments (e.g., `W`/`S`, `+`/`-`, or arrow keys).
- Send repeated keypresses (`w w w`) to adjust by steps, then confirm with Enter if prompted.

### Screen sync
- After any `send_keys`, call `get_display` to verify the program accepted the input.
- Use `run_until_screen` when waiting for a known prompt or state change.

### State-driven decisions
- Decide the next input based on the visible prompt text, not assumptions about prior state.
- If the prompt is ambiguous, send a safe key first (often Enter), then re-check the screen.
- If input appears to be ignored, confirm whether the screen expects INKEY vs INPUT and retry accordingly.
- If the UI is out of sync, restart the flow with a clean boot and re-wait for a known prompt.

## Load and Run Patterns

### Tokenized BASIC preferred
- `.BA` avoids the ASCII plus token memory spike that causes `?OM Error` on load.

### Clean start
- Use `run_basic_program` for a full cold boot and reliable initial state when starting a new session.
- Avoid cold booting mid-session unless the program appears locked up or irrecoverably out of sync.
- If a session desyncs (bad input, wrong screen), first try re-syncing with `get_display`/`run_until_screen` before restarting.

## Debug and Recovery
- If the program is stuck in a key loop, try a single `enter` or a single expected key, then re-check with `get_display`.
- For persistent failures, restart and use `run_until_screen` to re-sync on known prompts.

## Example Flow (based on SBONDS playthrough)
1. `run_basic_program` with `SBONDS.BA`.
2. For `Players(1-4)?` send `1 enter` (INPUT).
3. For `Individual dice? (Y/N)` send `n` (INKEY).
4. At trading prompt, select a stock with `8 enter` (INPUT), then press `1` (INKEY) to open buy screen.
5. On buy screen, send `w w w` to increase shares and `enter` to confirm.
