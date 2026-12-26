## Goal

```markdown
## What was seen

In the C# farm trial (`docs/research/csharp-farm-trial.md`, fault 1) four runs met in one landing batch, one of which turned on `RestorePackagesWithLockFile`.
The batch gate's restore rewrote five tracked `packages.lock.json` files, and the run halted in Finalize with "the task worktree could not be put back on its branch from the chain commit".
The hub's orch restored the files and resumed the run.

- `gateChainCommit` halts when the worktree is dirty after its gate (`internal/landingshed/finalize_batch.go`).
- The files were rewritten on the farm and copied back; a gate on the hub's machine restores in the worktree itself, so it should do the same, which was not tried.

## Idea

The worktree is clean before the batch gate starts, so every change to a tracked file after it is the gate's own. Discard those changes before the worktree goes back on its branch.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - batch-gate-pause-dirty-false-blame (class design, severity MEDIUM, open in rounds 1)
  - detach-discard-seam-listings-missing (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
