# Spectra — Agent Build Guide

**Read `Spectra_PRD_Complete.md` for full specs. This file is the condensed quick-start.**

## What You're Building

An iOS mobile agent that reads accessibility trees (not screenshots) to control apps. Python, facebook-wda, Gemini API.

## Architecture

```
User input → TaskRouter → PlanPreview → [Agent Loop] → Done
                                              │
                            ┌─────────────────┼─────────────────┐
                            v                 v                 v
                      TreeReader          Planner           Executor
                      (observe)           (think)            (act)
                            │                 │                 │
                            v                 v                 v
                      tree_parser.py    Gemini API        WDA commands
                                        (12 tools)       (tap, type, scroll)
                                              │
                                    ┌─────────┼─────────┐
                                    v         v         v
                                 Memory    Gates    Takeover
```

## Files to Build (in order)

| Priority | File | What It Does |
|----------|------|-------------|
| 1 | `core/tree_parser.py` | XML → compact `[ref] Type "label"` text + ref_map with coordinates |
| 2 | `core/tree_reader.py` | Wraps WDA + tree_parser + screenshot fallback |
| 3 | `core/planner.py` | Gemini API with 12 tools, system prompt, prompt caching |
| 4 | `core/executor.py` | Tool calls → WDA HTTP commands |
| 5 | `core/stuck_detector.py` | Detects loops (3x same screen, 3x same action) |
| 6 | `core/memory.py` | Key-value store for cross-app data |
| 7 | `core/gates.py` | Pauses before "Send"/"Buy"/"Delete" actions |
| 8 | `core/takeover.py` | Pause agent, give user manual control, resume |
| 9 | `core/plan_preview.py` | Generate step plan for complex tasks, user approves |
| 10 | `core/router.py` | "order food" → opens DoorDash; "get a ride" → opens Uber |
| 11 | `core/background.py` | Run agent loop in background thread with callbacks |
| 12 | `core/agent.py` | Main orchestrator — ties everything together |
| 13 | `voice/listener.py` | speech_recognition microphone input |
| 14 | `recorder/recorder.py` | Append actions to .spectra JSONL |
| 15 | `recorder/replayer.py` | Replay .spectra file with element matching |
| 16 | `recorder/matcher.py` | Exact → fuzzy → position element matching |
| 17 | `ui/terminal.py` | Rich terminal dashboard |

## Critical Data Contracts

### ref_map (passed from TreeReader → Executor)

```python
ref_map: dict[int, dict] = {
    1: {
        'type': 'XCUIElementTypeCell',    # Full XCUIElementType string
        'label': 'Wi-Fi',                 # Element label/name
        'value': 'Connected',             # Element value (may be empty)
        'x': 0,                           # Position x (pixels)
        'y': 200,                         # Position y (pixels)
        'width': 390,                     # Element width (pixels)
        'height': 44,                     # Element height (pixels)
    },
    2: { ... },
}
```

### metadata (returned by TreeReader.snapshot())

```python
metadata: dict = {
    'app_name': 'Settings',              # Current foreground app
    'keyboard_visible': False,           # XCUIElementTypeKeyboard present
    'alert_present': False,              # XCUIElementTypeAlert present
    'perception_mode': 'tree',           # 'tree' or 'screenshot'
    'screenshot_b64': None,              # Base64 PNG if fallback triggered
}
```

### Planner action (returned by Planner.next_action())

```python
action: dict = {
    'name': 'tap',                       # Tool name
    'input': {                           # Tool parameters (schema varies by tool)
        'ref': 4,
        'reasoning': 'Tapping Wi-Fi to open settings'
    }
}
```

## How Tapping Works

1. WDA XML includes `x`, `y`, `width`, `height` on EVERY element — always present, always accurate
2. `tree_parser.py` stores these in `ref_map` keyed by ref number
3. Gemini only sees `[4] Cell "Wi-Fi"` — never sees coordinates
4. Gemini returns `{tool: "tap", ref: 4}`
5. Executor looks up ref 4 → taps center point: `(x + width/2, y + height/2)`

**Edge cases:**
- Off-screen elements DON'T EXIST in the tree (cell recycling) — must scroll first
- Elements behind alerts have stale coordinates — handle alerts first
- Zero-size elements (`width=0` or `height=0`) must be filtered out — not tappable

## Tree Parser Filtering Rules

**Skip:** StatusBar, ScrollBar, Key, Keyboard, PageIndicator, invisible (`visible="false"`), zero-size (`width=0` or `height=0`), unlabeled Other/Group containers (but recurse into children)

**Keep interactive:** Button, TextField, SecureTextField, SearchField, TextArea, Switch, Slider, Link, Cell, Tab, SegmentedControl

**Keep structural:** NavigationBar, TabBar, Alert, Sheet

**Output format:**
```
[1] NavBar "Settings"
[2] Cell "Wi-Fi" → "Connected"
[3] Cell "Bluetooth" → "On"
[4] Switch "Airplane Mode" → "0" [disabled]
```

## All 12 LLM Tools (for planner.py)

| Tool | Key Params | When Used |
|------|-----------|-----------|
| `tap` | ref | Tap element by ref number (primary mode) |
| `tap_xy` | x, y | Tap coordinates (screenshot fallback only) |
| `type_text` | ref, text | Type into text field |
| `scroll` | direction (up/down) | Reveal off-screen content |
| `go_back` | — | Navigate back |
| `go_home` | — | Press home button |
| `wait` | seconds (1-5) | Wait for loading |
| `remember` | key, value | Store value in cross-app memory |
| `handoff` | reason | Pause for user (passwords, payment) |
| `plan` | steps[] | Generate action plan for complex tasks |
| `done` | summary | Task complete |
| `stuck` | reason | Cannot proceed |

Full JSON schemas are in `Spectra_PRD_Complete.md` Section 5.3.

## System Prompt Key Sections

The system prompt (in `planner.py`) must teach Gemini:

1. **How to read the tree** — refs regenerate every turn, never reuse old ones
2. **iOS patterns** — nav bars, tab bars, alerts are modal, keyboard behavior, scrollable containers
3. **Memory** — use `remember` to store values across app switches, memory appears in MEMORY section
4. **Safety** — NEVER enter passwords (use `handoff`), before tapping "Send"/"Buy"/"Delete" explain reasoning
5. **Planning** — use `plan` tool first for complex multi-app tasks
6. **Rules** — one action per turn, scroll before giving up, handle alerts first, verify before `done`

## Confirmation Gate Trigger Labels

These element labels (case-insensitive substring match) trigger a user confirmation prompt before execution:

```python
SENSITIVE_LABELS = [
    'send', 'submit', 'place order', 'confirm order', 'pay',
    'purchase', 'buy now', 'delete', 'remove', 'book ride',
    'confirm booking', 'checkout',
]
```

Also trigger on: SecureTextField elements (password fields), any element where planner reasoning mentions "send", "purchase", "confirm", "pay".

## Task Router App Registry

```python
APP_REGISTRY = {
    'rideshare': [
        {'name': 'Uber', 'bundle_id': 'com.ubercab.UberClient'},
        {'name': 'Lyft', 'bundle_id': 'com.zimride.instant'},
    ],
    'food_delivery': [
        {'name': 'DoorDash', 'bundle_id': 'com.doordash.DriverApp'},
        {'name': 'Uber Eats', 'bundle_id': 'com.ubercab.UberEats'},
    ],
    'grocery': [
        {'name': 'Instacart', 'bundle_id': 'com.instacart.client'},
    ],
    'messaging': [
        {'name': 'Messages', 'bundle_id': 'com.apple.MobileSMS'},
    ],
    'settings': [
        {'name': 'Settings', 'bundle_id': 'com.apple.Preferences'},
    ],
}
```

Open apps via: `xcrun simctl launch booted {bundle_id}`

## WDA Connection

```python
import wda
client = wda.Client('http://localhost:8100')

# Get accessibility tree
xml = client.source()            # Raw XML string

# Actions
client.tap(x, y)                 # Tap coordinates
client.send_keys('text')         # Type text
client.swipe_up()                # Scroll down (counterintuitive)
client.swipe_down()              # Scroll up
client.swipe(0.05, 0.5, 0.8, 0.5, duration=0.3)  # Left-edge swipe (go back)
client.home()                    # Home button
client.screenshot()              # Returns PNG bytes
```

## Testing Checklist

After building each module, verify:

- [ ] `tree_parser.py`: Settings screen produces 20-40 refs, < 500 tokens, no zero-size elements
- [ ] `tree_reader.py`: Returns `perception_mode: 'tree'`, correct `keyboard_visible` and `alert_present`
- [ ] `planner.py`: Given a tree + task, returns a valid tool call (not chatty text)
- [ ] `executor.py`: `tap` hits correct coordinates, `type_text` focuses field first, `scroll` works in correct direction
- [ ] `stuck_detector.py`: Triggers after 3 identical tree hashes
- [ ] `memory.py`: Store and recall works, `format_for_prompt()` produces readable text
- [ ] `gates.py`: Triggers on "Send" button, doesn't trigger on "Wi-Fi" cell
- [ ] `agent.py`: "Turn on Dark Mode" completes in < 5 steps on Settings app
