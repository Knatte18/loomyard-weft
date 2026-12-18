---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1, F4** (commit `f1b40d8fb`):
  - Deleted the three-row loop in `internal/lymtemp/sweep_test.go` that filled the `removeDenied` seam with hand-written removers.
  - Replaced `TestRemoveSubordinateTreeRemovesATreeTheUserCannot` in `internal/cleanupcli/subordinatetree_linux_test.go` with `TestSweepUserTempRemovesATreeTheUserCannot`.
    It sets `TMPDIR` (so it is not parallel), opens the root with `lymtemp.ProcessRoot`, and builds `<root>/rdead/stores/neve` owned by mapped id 1.
    It ages `rdead` with `os.Chtimes`, runs `sweepUserTemp(t.Context(), true)`, and asserts the candidates, no failures, and `rdead` gone.
    The skip on a host with no subordinate id stays.
  - F4: the namespace `rm -rf` cleanup is registered before the setup script.
  - Red-check: `TestSweepUserTempRemovesATreeTheUserCannot`, run with `--host local` (the farm host skips it), failed with the denied branch at `internal/lymtemp/sweep.go:131` broken by `false &&`.
    It reported a failure `openfdat .../rdead/stores/neve: permission denied`, no candidates, and `rdead` still present.
    With the branch restored it passed; `git diff` on `sweep.go` was empty before the commit.
  - The commit records the removed rows as a `Loosened-Check` trailer.
- **F3** (commit `d6487f4c9`): the platform files decide whether a remover exists.
  - `subordinatetree_linux.go` gains `subordinateTreeRemover(ctx)`, a closure over `removeSubordinateTree`.
  - `subordinatetree_other.go` has `subordinateTreeRemover` return nil, and `removeSubordinateTree` is gone there.
  - `segments.go` calls `root.SweepRemovingDenied(apply, subordinateTreeRemover(ctx))`.
  - The doc comments of `sweepUserTemp` and `SweepRemovingDenied` are updated.
  - `GOOS=windows go vet ./internal/cleanupcli` compiles.
- **F2** (`_lym/landing/summary.md`, not committed since it lives under `_lym`): `**Door:** one-way`.
  The summary also names the new test and says that off Linux the verb passes no remover.
  `lym loom validate-description` reports ok.

Each commit's gate: `lym gate test --guards ./internal/lymtemp ./internal/cleanupcli` passed, and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, F1 deleted the rows for a failing remover's error joining the denial and for a non-permission error never reaching the remover: disputed, every fix worse.
  A row for either needs a hand-written remover filling the seam, which the review's own quote of PATTERN-test-stand-ins forbids for a seam another module fills.
  Neither case broke before, and a missing test for a single branch is no finding under the test-economy rule.

## Disputed

- Fork finding, fix-proposal LOW (see Self-check), ground `every fix worse`:
  evidence is `internal/lymtemp/sweep.go:131-135`, the guard and join in question, and the review's F1 quoting PATTERN-test-stand-ins.
  The end-to-end test in `internal/cleanupcli/subordinatetree_linux_test.go` covers the denied branch that fixes the review's premise.

## Deferred

None.
The end-to-end test skips on the farm host, which maps no subordinate id; it ran and passed on the local host.

## Handed to the parent

None.

## Rulings

None.
