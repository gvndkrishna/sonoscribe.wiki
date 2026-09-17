# Routines

A routine runs a sequence of existing [[Commands|commands]].

Say **routine** plus the routine name (or an alias), while holding **Fn+⌘**.

| You say | Result |
| --- | --- |
| `routine work` | Runs the routine named `work` |
| `routine office` | Runs a routine that lists `office` as an alias |
| `routine` | Does nothing |

Each step has an optional delay in milliseconds **before** that step. A missing command is skipped.

The name must not start with **routine**.

Secret routines only run when [[Lock]] is on and never [[Sync|sync]].
