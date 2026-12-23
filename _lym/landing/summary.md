# Remove Webster and build every plan with Weaver

Weaver has been the shipped default implementer, and keeping Webster as a second one cost a whole set of packages.
This change deletes `internal/websterengine`, `internal/webstercore` and `internal/webstercli`, with the `lym webster` command.
The recipe's implementer row now always builds with Weaver, and the `arras.implementer` choice is gone.

Also removed, since only Webster used them:

- its stencils and spec, the Claude hook that refused `lym webster` inside a fork, and Burler's plan executor halt block;
- `tools/forkaudit`, the sandbox suite, and the calibration and Webster profiles of `tools/tokencount`;
- the start base of `Batcher.Batch`.

The git reads and the rename tooling check that Weaver used now live in `internal/weaverengine`.
Callers of the verify failure parser use `internal/runplan` directly.

## One new rule in Weaver

Webster's secret file check moves to Weaver.
A batch whose commits add a path that `internal/secretpath` or `secret_paths` in `fabric.yaml` matches is not recorded,
also when a later commit deletes the file, and the run stops for the parent.
Commits that a parent merge brought in do not count; when the parent branch cannot be resolved, the wider range applies.
The check runs when an attempt's batch is about to be recorded, and when a stopped batch is checked again.
An attempt that reports `FAILED` or is lost is not checked at that point, so the next attempt still starts.

Two other rules of Webster's are dropped without a replacement:
its check of a merge made by a verify fixer, and its transcript audit of writes outside an implementer's files.

## What an existing hub sees

- Until reconciled, a default or worktree config file that still holds `gates.webster`, `agents.skills.webster`,
  `agents.efforts.webster` or `segment_colors.webster` fails to load,
  and the refusal names the `lym config reconcile` call to run.
- A config that still holds `arras.implementer` or a `webster.yaml` loads, and `lym config reconcile` removes both.
  A comment-only `webster.yaml` stays until `lym config reconcile --layer default --apply` is run from the prime worktree.
- The gate key `webster` is now `weave`, and reconcile renames it in `gate.yaml`, so the hub keeps its tiers.
  `webster-fix` is dropped.
- A `weaver.yaml` whose `verify_gate` still says `webster` is refused, and the message names `weave`.
  Reconcile does not change that value.
- The agent role `webster` is now `weaver`.
  Its `agents.skills` and `agents.efforts` entries, and `segment_colors.webster`, move to the new name.
- A run that Webster began and did not finish cannot be continued:
  Weaver reads only its own state, so it does not see the batches Webster recorded.
  Finish such runs before installing.

## To check by hand

- No real plan was run with Weaver on this version.
- In `shed-template-driver-guide.md`, check that the line on a hand-resolved merge-in matches what Weaver does.
- Check that `contracts/specs/shed-recipe-spec.md` describes no choice of implementer.
- Check that the secret file check in `internal/weaverengine/record.go` leaves out files a parent merge brought in.

## Merge danger

**Door:** one-way
**Blast radius:** weaver
