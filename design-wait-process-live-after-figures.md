# Measure the grown heap of waiting loom step, dobby and pusher once installed

`wait-process-live-after-figures` · Task · research, loom, shed, gate · starting · Worktree-Create

Depends on: [`lym-wait-process-fold`](design-lym-wait-process-fold.md)

## Problem

The fold of wait-only processes and the start heap cut (lym-wait-process-fold) were measured from a test at each waiting command's start only.
The heap a process grows while it works was not measured after the change, nor after the object-cache bound of lym-idle-process-memory.
The before table, from the installed binary with eleven runs in flight: a waiting loom step 167-227 MB anonymous, beam dobby 264 MB, the board worktree's loom pusher 299 MB.

## Scope

Once both changes are installed, read the anonymous memory (/proc/<pid>/smaps_rollup) of a waiting loom step, the dobby and the pusher, and of all of one Go-driven run's processes, and compare with the before table.