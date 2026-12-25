# A landing gate that rewrites packages.lock.json halts the run

`batch-gate-lock-file-halt` · Task · bug, landing, dotnet · running · Code-Burler-Review

## What was seen

In the C# farm trial (`docs/research/csharp-farm-trial.md`, fault 1) four runs met in one landing batch, one of which turned on `RestorePackagesWithLockFile`.
The batch gate's restore rewrote five tracked `packages.lock.json` files, and the run halted in Finalize with "the task worktree could not be put back on its branch from the chain commit".
The hub's orch restored the files and resumed the run.

- `gateChainCommit` halts when the worktree is dirty after its gate (`internal/landingshed/finalize_batch.go`).
- The files were rewritten on the farm and copied back; a gate on the hub's machine restores in the worktree itself, so it should do the same, which was not tried.

## Idea

The worktree is clean before the batch gate starts, so every change to a tracked file after it is the gate's own. Discard those changes before the worktree goes back on its branch.
