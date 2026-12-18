---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The two loomcore functions take the read's error and return the answer with the error, not a failed flag and an error-stands flag, so the wiring needs no branch of its own. TaskRemoteTip has its own rule, TrackingTipRead, since ClassifyUpstreamRead's absent case means no configured upstream."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (commit `19f3f6c4e`): the record-commit step takes `deps.PullRequest` from `landingDeps`, and no longer calls `pullRequestDepsGuardedBy`.
  It writes the template pair's run status at Finalize, so the production pre-push check skips, and removes the file in a cleanup.
  The facts the review left unverified hold: the check reads the status at call time (`internal/loomcli/prepush.go:205-208`),
  the committer takes no `pushSkipped` argument and the origin-at-head assertions pass, and the later steps of the family pass.
  No assertion changed.
- **F3** (commit `b06b57f1f`): `HeldCommitRead` and `TrackingTipRead` in `internal/loomcore/landingreads.go` hold the two rules,
  with table rows in `TestHeldCommitRead` and `TestTrackingTipRead`.
  The `landingdeps.go` ratchet entry drops to 1160, and the change description's line count and rules table follow.
  Red check: with both functions passing the read through,
  `AFailedReadOfAPrunedCommitReadsAsNotHeld` failed with `false, read failed; want false, <nil>`
  and `AnAbsentRefIsNoTip` failed with `"", read failed; want "", <nil>`.
- **F4**: two bullets added under `## Design decisions` in the change description.
  `lym loom validate-description` passes.
- **F5, F6** (commit `98880ef57`): the commit carries the `Loosened-Check: PairSlugOfAnswersEachWorktree` trailer,
  and the pair-hub test comment counts three steps on hubs of their own.

The guarded test run over `internal/loomcore` and `internal/loomcli` passed, as did the comment lint and the whole `internal/loomcli` integration run.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW, the change description's git-call figures may have risen with F1: disputed, premise false (below).

## Disputed

- **Self-check, fix-code-consistency, LOW** (`premise false`): the reads family run alone at head makes 847 git calls, the figure the description states
  (`_lym/landing/summary.md`, the `reads` row).
  The whole package made 8,877 against the stated 8,878, so it did not rise either.
  Evidence: the `lym test cost:` lines of `_bolt/.lym/gate/runs/20261218T123453Z-tier1-1233091.log` and `20261218T123518Z-tier1-1234828.log`.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
