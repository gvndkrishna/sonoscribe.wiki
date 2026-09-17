# Voice-variables

Named values you can drop into command, routine, and text phrases.

Create them in [[Dashboard]] → voice. Names are `hello` style: start with a letter, then letters, digits, or `_`. The name `routine` is reserved.

## Slots in a phrase

| Slot | Spoken | Bound value |
| --- | --- | --- |
| `{1}`, `{2}`, … | that word | the spoken word |
| `{name}` | the variable’s name | the variable’s **value** |
| `{*}` | the rest of the utterance | remaining words (`{name}` tokens inside it expand) |

Examples:

- Phrase `open {1}` + you say `open safari` → `{1}` is `safari`
- Variable `hello` = `Greetings` + phrase `insert {hello}` + you say `insert hello` → inserts `Greetings`

## Rules

- A phrase cannot start with a slot
- `{*}` must be the last token
- An exact phrase wins over a slotted phrase (`open safari` beats `open {1}`)
- Among slotted phrases, more literals win; `{name}` beats `{*}`

## Secrets

A variable marked **secret** only expands when [[Lock]] is on. A public command that uses `{secretname}` also fails to match until lock is on. Secret variables never [[Sync|sync]].
