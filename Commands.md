# Commands

Hold **Fn+⌘**, say a phrase from the library, release. The whole utterance must match.

Edit phrases in [[Dashboard]] → commands.

## Types

| Type | Effect |
| --- | --- |
| keyboard | Recorded keystrokes, or enter / backspace / delete last word / delete last sentence / scratch that |
| website | Opens an `http(s)` URL |
| app | Launches a macOS app |
| file | Opens a file or folder |
| system | mute, unmute, volume, media keys, lock, sleep, display sleep, screenshot |
| script | User-level bash or AppleScript (no elevation) |
| text | Inserts the command’s text (slots allowed) |

A phrase may be several words. It must not start with **routine**.

Optional **Works in** limits the command to listed apps. Optional **devices** limits it to listed Macs.

## Built-in keyboard phrases

`enter` · `backspace` · `delete last word` · `delete last sentence` · `scratch that` / `undo that` / `delete that`

## Mix with dictation

Hold Fn to dictate, then press ⌘ without releasing Fn: what you already said is pasted, then you can speak a command. Release ⌘ to return to dictation. Release Fn to finish.

## Secrets

A command marked **secret** only matches when [[Lock]] is on. Secrets never [[Sync|sync]].
