# Lock

Optional 4-digit PIN for this Mac. Enable it in [[Dashboard]] → settings → account.

| | |
| --- | --- |
| PIN | 4 digits, stored as a hash in Keychain |
| Auto-lock | 5, 10, 15 (default), 30, 45, or 60 minutes of dashboard idle |
| Overlay | Full dashboard lock screen when the session expires |

PIN is required again to change username, set up sync, or edit secrets.

## Secrets

Commands, routines, and voice variables can be marked **secret**.

- They stay on this Mac and never [[Sync|sync]]
- They only **match** while lock is enabled
- The dashboard hides them until you unlock and use the eye control

Turning lock off does not delete secrets; they stop matching until lock is on again.
