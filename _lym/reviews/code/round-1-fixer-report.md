---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The review proposed passing the account directory from checkStart through a changed Check or checkFunc signature. The probe instead takes it from the confinement's own Values[PlaceholderAccountDir], so no signature or test seam changes.
  - id: F2
    disposition: fixed-differently
    reason: The review's shift-and-append rebuild of "$@" drops the original entries before the closing chmod restore needs them. The walk keeps the originals for the restore, records which entries were writable as a flag string, then rebuilds "$@" from the flags. The stat flavour choice, the per-entry rerun and the dropped set -f and IFS follow the review.
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Commit `tenting: fix F1, F2, F4`, one group because F1 and F4 both name `internal/shuttleengine/tenter.go` and F1 and F2 both name the probe.

- F1, `internal/tenting/tenting.go`, `internal/tenting/writeprobe.go`:
  `Check` passes `c.Values[PlaceholderAccountDir]` as a third script argument, after the nonce and the read count.
  The probe resolves it with `pwd -P` and `find` prunes that path beneath each guarded directory, so the account directory's deliberate write grant under `~/.local/state/lym` no longer counts.
  Fixed differently from the review's proposal: the review had `checkStart` pass the directory in, which needs a new parameter through `checkFunc` and its test seams.
  `TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree` in `internal/tenting/agentpolicy_hub_linux_test.go` now wants only `ownPath`, and its doc comment says the walk skips the account directory.
  Red-checked: with the `-path "$skip" -prune -o` removed from the `find`, that test ran in tier1 and failed, with the state directory in `Check().Writable`.
  With the prune restored it passes, and `git diff` shows only the intended changes.
- F2, `internal/tenting/writeprobe.go`:
  the walk no longer joins writable entries with newlines, and `set -f` and `IFS=$nl` are gone.
  It tests each entry and records the result in a flag string, restores the modes over the full list, then keeps only the writable entries in `"$@"`.
  It picks the `stat` flavour once, runs one `stat` for the batch, and reruns per entry only when that fails, printing `-` for the entry that fails.
  Fixed differently from the review's proposal for the reason in the frontmatter.
  No test was added: the stat-failure path has no test of its own, and the finding is not a coverage gap that broke before or guards critical state.
- F3, `_lym/landing/summary.md`: replaced the cost sentence with the one the review gives, added the account-directory skip and the batch fix to what changes, and kept the by-hand end-to-end check, which F1's fix now allows.
  `lym loom validate-description` answers `ok`.
  This file lies under `_lym`, so it is not in the commit.
- F4, `internal/shuttleengine/tenter.go`: `checkStart`'s doc names the report clause, as proposed.

Gate: `lym gate test --guards ./internal/tenting ./internal/shuttleengine` passed in every tier it ran, and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency: returned no findings.
- fix-proposal: returned no findings.

Each lens report is saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
