---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The rule is applied as proposed, but the file self-glyph rename pair is not named as an example, since the golden plan already holds one (internal/planparser/testdata/goodplan/05-rowmapper-rename.md:5); the card names the pair under language: none instead."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Fixer report — plan, round 1

All edits are to plan files under `_lym/plan`.
`lym loom validate-plan` answers `ok: true` on the final text, with informational findings only.
No test was run or changed, so nothing was red-checked.

## Changes

- F1, card 12: the typed caller coverage leg names the two slotted-index steps and the `loadEnv` step, which the review read as losing their only test.
  Unverified, as the review says: that each kept step still fails once its code is broken.
- F2, card 27: `fixInstructionFiles` moves into the rig helper file.
- F3, card 15: a second input reaching a different branch gets a row, and so does a silent case the golden plan does not hold.
  The estimate is now about 2 seconds, and the tier0 budget decision in `00-overview.md` follows (sum under 3 seconds).
- F4, card 8: the Ahead-Await and local-landing paragraph and its two Edit targets are gone; the Intent's ledger line and the ImpactSummary follow.
- F5, card 12: the typed leg's cases and steps keep `t.Parallel()`; only the git legs run serially.
  The card states that `tier1` wall time may rise and that no timing is measured.
- F6, card 7: the stencil step removes a leftover pins file (`shedrun.StencilPinsFile`, read in `internal/shedrun/stencilpins.go`),
  asserts the pins equal `stencilstore.Pins` after the first entry, and again after the second.
- F7, card 12: the `EncloseAt` leg holds the unknown-revision case.
- F8, `00-overview.md`: the `burlerengine` bullet says card 29 removes the outcome tables.
  The review's unverified point is settled: the write surface covers the whole plan directory, and the plan validates.
- F9, card 21: names where `assertReviewBudget` and `builtProducer` go.
- F10, card 19: `withCurrentSettingNames` and `renameSettingRefs` move into `recipe_test.go`.
- F11, card 31: the keep marker stays on `TestParentCopyPath`, with its reason naming the new table's settle rows.
  The card states that the copy's path in those rows is the one expected value that is no literal.
- F12, card 28: `conclude_test.go` is in the Create list and `TestConcludeHalf` opens at tier 0.
  The word `untagged` is left out of that line, since `validate-plan` refuses a line that states both it and a tier.

## Self-check

- fix-consistency, MEDIUM (card 31: a derived path against the card's "from literals"): fixed; the card states the exception.
- fix-claims, MEDIUM (card 15: the file-pair example is in the golden plan): fixed; the example is dropped.
- fix-claims, MEDIUM (card 31: the same conflict as fix-consistency): fixed, merged with it.
- fix-proposal, MEDIUM (card 15: the same file-pair example): fixed, merged with fix-claims.
- fix-proposal, MEDIUM (card 31: the same conflict): fixed, merged with fix-consistency.
- fix-affected-set: no findings.

Every fork returned a report, and none created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
