# How-it-works

## Input

A Quartz event tap watches the Fn / Globe flag. It does not swallow keys.

```
Fn down  → start 16 kHz mono capture
Fn+⌘     → command mode (can start mid-hold)
Fn up    → stop capture, queue the take
```

Holds under 250 ms with no command mode are discarded.

## Dictation path

```
audio → child Whisper process → filler/punctuation cleanup → clipboard paste (⌘V)
```

Whisper runs in a **child process** so MLX/Metal is never initialized in the same process as AppKit. Default model: `mlx-community/whisper-large-v3-turbo`.

## Command path

```
audio → Whisper → command cleanup → match phrase → run action
```

Match order: exact phrase, then slotted patterns (more literals win; `{name}` before `{*}`). App-scoped phrases beat globals when the frontmost app was recorded at command-mode start.

The matcher uses the **usable** library: if [[Lock]] is off, secret items are omitted.

## Dashboard

A stdlib HTTP server on `127.0.0.1:8741` serves the static UI and JSON APIs. The menu extra opens that URL. `LSUIElement` keeps Sonoscribe out of the Dock.

## Data

`~/Library/Application Support/Sonoscribe/`

| File | Contents |
| --- | --- |
| `library.json` | commands, routines, variables |
| `settings.json` | theme, model, lock flags, sync dest, devices |
| `stats.json` | WPM, counts, activity |

`.app` launches log to `~/Library/Logs/Sonoscribe/sonoscribe.log`.

## Sync

Push/pull merges an encrypted JSON snapshot in object storage. See [[Sync]].
