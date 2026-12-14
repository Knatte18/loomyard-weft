# Dependency-Await halts failed when a held board lock defers a push

`dependency-await-board-lock` · Task · bug, loom, board

Depends on: [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md), [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md), [`all-hubs-view`](design-all-hubs-view.md), [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md), [`gate-runs-view`](design-gate-runs-view.md)

Imported from [issue #460](https://github.com/Knatte18/loomyard/issues/460).

**What happened.** A run halted `failed` at `Dependency-Await` (anomaly `producer-hard-failure`), and two halt notes with separate traces about 20 seconds apart carry the same error:

```
loomshed: Dependency-Await: clear the plan-ahead mark: board: a held board lock deferred the push of the commit, and the board is still ahead of origin: run `lym board sync`, then re-run the verb
```

**Why it is abnormal.** A held board lock is contention that passes by itself, yet it ends the row as a hard failure that asks for a manual `lym board sync`.

**What to do.** Have the row wait for the lock or retry the deferred push itself, and class the outcome as transient if it still cannot push.

Provenance: tent-git-host-runs/loom-halt.md, tent-git-host-runs/loom-halt-2.md
