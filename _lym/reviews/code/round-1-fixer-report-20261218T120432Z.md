---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The report's outcome and the index entry are rewritten as proposed, but the whole-package after figure is 8,855, not 8,735, because the steps F2 restored add git calls."
  - id: F2
    disposition: fixed-differently
    reason: "All six assertions are restored, but the pairSlugOf, risk-budget, unreachable-origin owner and tented-commit steps call their function directly rather than entering through a deps constructor or loomCLI member; the change description now says so."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed sentence says statusCommitPathspec stages paths, but it only returns a pathspec, so the comment says what the pathspec holds; the pawlwiring.go comment is reworded as proposed."
---

## Changes

- F1: the outcome in `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and its entry in `docs/research/README.md`.
- F2, restored assertions:
  - decision receivers, in `readsfamily_beamhub_test.go`;
  - the pull request record's commit, push and tented commit, in `readsfamily_landing_test.go`;
  - `output-paths` strand and refusal rows, in `wiringfamily_backendhub_test.go`;
  - the risk budget's committed-change and profile-block cases, in `wiringfamily_pairbudget_test.go`;
  - the unreachable-origin owner verdict and `pairSlugOf`, in `wiringfamily_pairhub_test.go`;
  - the circling hard cap's raise route, found by the self-check, in `wiringfamily_pairbudget_test.go`.
- F3: the unchecked re-read sentence is gone from `wiringTreeScope`'s doc comment.
- F4: the comments on `statusCommitPathspec` and `landingDobbyStartCommand`.
- `_lym/landing/summary.md`: the figures for the whole package, reads and wiring, the run counts behind them, and which steps call their function directly.
  `lym loom validate-description` passes.

No assertion was widened or removed, so no commit carries a `Loosened-Check:` trailer.

## Red checks

Each was run through `lym gate test --tier 1 ./internal/loomcli`, the code broken, then restored to a clean tree.

- `TestReadsFamily_OverTheBeamHub`: the project record's receivers failed with member pairs skipped;
  the task record's failed with an extra strand appended.
- `TestReadsFamily_OverAPairHub`, record commit step: origin-at-head failed with the push removed;
  the tented assertion failed with the tent ignored.
- `TestWiring_SeamsResolveDirsOverABackendAnchoredHub`: the strand and broken-record rows failed with the strand name ignored;
  the no-run row failed with the refusal disabled.
- `TestWiring_SeamsReadConfigAndRecordsOverAPairHub`:
  - `pairSlugOf`: the pair row and the prime row each failed under its own break;
  - risk budget: the low, high and refusal cases failed with the changed paths dropped,
    and the three unchanged-config cases failed with an empty config returned;
  - circling hard cap: failed with the raise route dropped;
  - owner verdict: both unreachable-origin rows failed with the local board read skipped.

## Self-check

- fix-code-correctness, LOW, failure message printed a pointer: fixed.
- fix-code-correctness, LOW, comment named a nonexistent `layered`: fixed.
- fix-code-correctness, LOW, `wiringfamily_pairbudget_test.go` header stale: fixed.
- fix-code-correctness, LOW, pair-hub test doc comment omits the second own-hub step: fixed.
- fix-proposal, MEDIUM, change description claims every step enters through a constructor or member: fixed.
- fix-proposal, LOW, `statusCommitPathspec` "stages" wording: fixed.
- fix-proposal, LOW, stale pair-budget and pair-hub comments: fixed.
- fix-proposal, LOW, "before these last cuts" has no antecedent: fixed.
- fix-code-consistency, MEDIUM, `wiringfamily_pairbudget_test.go` header stale: fixed.
- fix-code-consistency, LOW, pair-hub test doc comment and file header: fixed.
- fix-code-consistency, LOW, beam-hub test doc comment omits the receivers: fixed.
- fix-code-consistency, LOW, circling hard cap assertion still dropped: fixed.

## Disputed

## Deferred

## Rulings
