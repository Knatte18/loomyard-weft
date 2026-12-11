# halt note: a repeated halt shows only the first halt's history entry

`halt-note-repeat-history` · Task · bug, friction, loom · starting · Worktree-Create

Imported from [issue #434](https://github.com/Knatte18/loomyard/issues/434).

## What happened

Finalize halted at three separate times, and each wrote a halt note.
All three notes report `history_entries: 19` and end their history with the same line, the time of the first halt:

```
- Finalize / stuck / 2026-12-11T06:41:22Z
```

The second and third halts happened about 8 and 11 minutes later (`shed: step done ... outcome=stuck state=blocked`).

## Why it is abnormal

The status history folds a repeated budget-exempt Stuck into its last entry, counting it in `Repeats` and `LastAt` (`appendOrFold` in `internal/shedengine/run.go`).
The halt note's history rows carry only producer, outcome, first time and route (`internal/loomcli/halt.go`, `internal/haltnote`),
so a note for a repeat halt reads as stale and does not show that it is a repeat or when it happened.

## What to do

Render the repeat count and last time on a folded history row of the halt note.

Provenance: task `gitexec-hardening`, notes `loom-halt-2.md`, `loom-halt-3.md`.
