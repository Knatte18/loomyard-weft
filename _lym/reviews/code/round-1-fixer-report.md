---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Changes

- F2: `mergedBytes` in `internal/patternlint/lint.go` reads the overview at `merge.parentTip`,
  bounds the branch's size by `own := min(len(before), len(atFork)+len(after)-len(atParent))`,
  and takes off only the excess `own` holds over the limit.
  The `mergedBytes` and `Base.MergedBytes` comments say that only excess the merge still holds is taken off.
  The package doc in `internal/patternlint/doc.go` says the same (from the self-check).
  Gate with guards over `internal/patternlint`, `internal/loomcli` and `internal/loomshed` passed;
  `TestLintVerbs_OverPlainRepositories` passed at tier1 with the rows of `lintStepParentMerge` unchanged in result.
- F3: `contracts/specs/loom-plan-checks-spec.md` gains the two lines under the `pattern-card-headroom` bullet.
- F4: the row `AMergePastTheHardCapFails` is deleted from `lintStepParentMerge`.
  Read, not run: the `TestHeadroom` row `a merge left it past the hard cap` in `internal/pattern/headroom_test.go:40`
  expects a finding only because `HeadroomLimit` clamps to `MaxOverviewBytes`, so it fails without the clamp.
  `_lym/landing/summary.md` drops the case from the list; `lym loom validate-description` passes.
  The summary is untracked, so its edit is in no commit.
- F5: the `NewVerifyGate` doc comment gains the sentence that the headroom lint reads the working tree.
- No test was added or changed in assertions, so no red-check applies.
- Commits: one per finding, plus two for the package doc sentence (the first failed the comment lint, the second rewraps it).
  `lym loom lint-comments` passes on the final tree.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: `doc.go` still stated the old rule — fixed as proposed.
- fix-proposal, MEDIUM: the `min` formula cannot tell branch text the resolution cut from parent text it dropped,
  so a resolution that drops the parent's growth whole under-charges the branch — disputed, ground `every fix worse`:
  a byte count alone cannot tell the two cases apart, so the previous formula over-charged in the reviewer's case
  (`internal/patternlint/lint.go`, `mergedBytes`) and any distinction needs a content-level diff of the merge,
  which the finding's `fix` and this round's surface do not hold.

## Disputed

- Self-check finding from fix-proposal (MEDIUM), ground `every fix worse`:
  the case where the resolution drops the parent's 150 bytes and keeps the branch's 250 charges 0 where 50 would be exact.
  The previous formula charged the reviewer's case wrongly the other way.
  Evidence: `internal/patternlint/lint.go` `own := min(...)` in `mergedBytes`.
  No test row builds a resolved conflict; none was asked for.

## Deferred

None.

## Rulings

None.
