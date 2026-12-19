## Goal

```markdown
## Problem

The fold of wait-only processes and the start heap cut (lym-wait-process-fold) were measured from a test at each waiting command's start only.
The heap a process grows while it works was not measured after the change, nor after the object-cache bound of lym-idle-process-memory.
The before table, from the installed binary with eleven runs in flight: a waiting loom step 167-227 MB anonymous, beam dobby 264 MB, the board worktree's loom pusher 299 MB.

## Scope

Once both changes are installed, read the anonymous memory (/proc/<pid>/smaps_rollup) of a waiting loom step, the dobby and the pusher, and of all of one Go-driven run's processes, and compare with the before table.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Measure the new image now and again at the run's end

Decision: Take the smaps_rollup snapshot now of every process on the new image, ages named, and a second snapshot of the same kinds as the last step before the write-up; report both with ages. Restart nothing, and do not wait an hour.

Rationale: The orch never restarts the dobby for a measurement, and a run never waits for a quiet or aged machine; two snapshots with ages show the growth the run can see, and the pusher already shows it.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
