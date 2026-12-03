---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (commit `753218f7c`): `originOwnBranch` in `internal/fabricengine/pairbranch.go` reads only the slug's own pair names, task branches first and then records branches, and lists no branch under another prefix.
  Its doc comment says so.
  No test was added, so no test pins the two-other-prefix case.
- **F2** (commit `ef40a9a9d`): `Topology.RemoveRefusal` takes `remote` and passes it to `refuseRemoval`.
  The `refusal` field, its closure and its call site in `internal/pairteardown/teardown.go` pass `req.Remote`.
  The fake in `teardown_test.go` and the snippet in `teardown_enforcement_test.go` carry the new signature; no assertion changed.
  The facts the review left unverified: a search of `internal`, `contracts` and `docs` showed one production caller and one test stand-in, and no local request sets `Remote`.
  The change description now says the probe makes the same read.
- **F5**: `_lym/landing/summary.md` reads `**Door:** one-way`.
- **F6** (commit `9880afca5`): the no-`--into` clone is the step `CloneWithoutIntoUsesTheResolvedCwd`, last in `TestCommand_CloneAndReconcileOverAClonedHub`, with its own fixtures and caller cwd.
  The flow's doc comment and the change description name the step.
  Red-check: with `cloneDestination` in `internal/fabriccli/clone.go` returning `filepath.Join(cwd, "..")` for an empty `--into`, the step ran and failed at `cli_test.go:348` ("was not created under").
  The break was restored and `git diff` was empty.

`lym loom validate-description` passed after the last edit of the change description.

- **Comment breaks** (commits `40a141f01` for F6 and `24fdd08ee` for F2): the gate found a comment line wrapped mid-sentence in the doc comment of `TestCommand_CloneAndReconcileOverAClonedHub` and in that of `Topology.RemoveRefusal`.
  Both are rewritten as one sentence per line; no code changed.

Gate, before the F1, F2 and F6 fix commits: tier0 over `internal/fabricengine`, `internal/fabriccore`, `internal/pairteardown` and `internal/fabriccli` had no failure,
and so did tier1 over the same packages but `internal/fabriccore`.
Gate, before the comment-break commits: tier1 over `internal/fabricengine` and `internal/fabriccli` had no failure.

## Self-check

- fix-code-correctness: no findings.
- fix-affected-set: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW: fixed.
  The change description still said the clone flow "clones once"; it now says the flow clones one hub, then reconciles it.

## Disputed

## Deferred

## Rulings
