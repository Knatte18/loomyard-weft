---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed wording named only the parent branch as the base, which F2 made incomplete; the template names the merge record's parent tip first, then the parent branch, and HEAD where no parent applies or outside a hub."
  - id: F5
    disposition: fixed-differently
    reason: "The base is not skipped for a key without the comments step, since F1's line needs it, so every gated call reads it once; such a key no longer prints that a comments lint reads only changes since HEAD, and names an unreadable merge base inside F1's line instead."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed \"fix only the listed failures\" would forbid fixing an unlisted failure the fixer's own edits caused; both bodies say \"fix the listed failures and any your edits caused, then write your reply\"."
  - id: F8
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1, F5** (`internal/gatecli`): both lint call sites go through `runKeyLints`.
  For a key whose `lints` name no `comments` it prints that the call linted no comments and names `lym loom lint-comments --base <base>`.
  `doc.go` and the change description say so.
  The new row in `TestGateTest_DiffBaseDerivation` was red-checked with the `printLine` removed: the step failed for want of the line.
- **F2**: `commentLintBase` takes the merge base with the merge record's merged tip, and falls back to the parent branch; an unreadable record is logged and read as absent.
  The unverified import was checked: `internal/landingshed` and `internal/loomengine` were already transitive dependencies of `internal/gatecli`, and neither depends on it.
- **F3**: the change description's door is one-way; `lym loom validate-description` passes.
- **F4**: `internal/gateslot/template.yaml` states the base of each lint step.
- **F6, F7**: wording in `webster-body-verify-fix.md` and `gatefix-body-darn.md`; the change description's cold fixer bullet follows.
- **F8**: `TestRenderPrompt` wants `25 minutes`.
  Red-checked with `timeBudgetText` rendering `min`: the test failed with `RenderPrompt() lacks "25 minutes"`.
  The commit carries a `Loosened-Check` trailer.
- **Self-check, merge record**: a new part of the same `TestGateTest_DiffBaseDerivation` step writes a record naming a tip ahead of the parent branch.
  Red-checked with the record branch disabled: the step failed on the base named and on the finding in the merged tip's own comments.
- **Self-check, re-run commands**: the cut line of the failure report and `gatefix-body-card.md` give `lint-comments` its base.
  The changed `TestRenderFailureReport` expectation was red-checked with the recorded command ignored: the cut-line subtest failed.

## Self-check

- fix-consistency, MEDIUM, change description still said the fixer "stops there": fixed.
- fix-consistency, MEDIUM, template names only the parent branch as the comments base: fixed.
- fix-code-correctness, MEDIUM, the same template sentence: fixed.
- fix-code-correctness, LOW, "fix only the listed failures" forbids fixing an own regression: fixed-differently, with the wording fix-proposal suggested.
- fix-code-correctness, LOW, no test drives the merge-record base: fixed.
- fix-affected-set, LOW, the card body and the cut line name bare `lym loom lint-comments`: fixed.
- fix-proposal, MEDIUM, F7 wording contradicts its bullet's condition: fixed.
- fix-proposal, LOW, F4 wording is stale after F2 and misses the worktree with no parent: fixed.

## Gate

`lym gate test --gate code-burler-fix` passed on the committed tree: tier1 and the guard step, no failures.

One earlier local run of `--tier 0 --tier 1` over the changed packages ran no failing test but failed on the package time budget of `internal/gatecli` (171.6s, 128.0s in the re-run, budget 110s).
Its slowest tests listed are farm and start-script tests this round did not touch.
The same packages passed with `--host farm`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
