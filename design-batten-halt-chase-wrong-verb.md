# The chase of a halted batten run names no batten verb

`batten-halt-chase-wrong-verb` · Note · bug, dobby, batten

Depends on: [`stall-watch-holes`](design-stall-watch-holes.md)

## Seen

`tenting-na-without-landlock` stood 808 awake minutes from 2026-12-15 06:50 UTC, with its work landed at 07:08.
Its child and its batten run had both stopped.
The orch resumed the child, then read the chase of the batten stop as one it had already settled.

## Cause

`chaseLine` in `internal/dobbyengine/knockoff.go` picks `lym batten run` and `lym batten goto` as a batten stop's way forward,
but uses that text only for an arbiter or an unsettled halt.
A halt handed to the orch gets "settle the halt", and, after a recorded decision, `lym loom resume` in the task worktree,
which resumes the child and not the batten run.

## Idea

- The chase of a halted batten run names the batten run as what stands, and its batten verbs.
- The decision tail names the verb that fits the stop.
- The knock-off post says the same.

Report: `docs/research/stall-watch-holes.md`, cause 3.
