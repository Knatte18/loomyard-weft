# Fold lym wait-only processes and heap-profile each long-lived kind

`lym-wait-process-fold` · Task · enhancement, loom, shed, gate · starting · Worktree-Create

Depends on: [`lym-idle-process-memory`](design-lym-idle-process-memory.md)

## Problem

Each run keeps `loom drive`, an `--until-stop` keeper and its detached waiter, `loom checklist` and `creel hook-wait` alive.
`lym-idle-process-memory` bounded the go-git object cache and set GOGC for waiting commands,
but its review left two findings outside it:
no wait-only process is folded away, and no verb loads less;
and no heap profile or after figure was taken.
Its before table puts `loom step` at 167-227 MB and `beam dobby` at 264 MB.

## Scope

1. Fold each process that only waits for another into the process it waits on.
2. Load only what each verb needs at start.
3. Heap-profile every long-lived process kind, `gate` kinds included, from a test, and state the figures and a per-run total before and after in the change description.

Goal: a few MB per waiting process and tens of MB per run.