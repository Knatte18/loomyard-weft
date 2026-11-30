---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The record-read error does not say to repair the record by hand, since contracts/specs/refusal-spec.md never counts a hand edit of a lym-owned state file as a way forward. It names a git checkout of the record from the records history, then the goto and resume."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1 (fixed differently).**
  The three unreadable-snapshot errors in `internal/loomshed/aheadscope.go` end in a `way forward:` clause, and the two listing errors name the goto to Ahead-Check and the resume.
  The record-read error names the record, `git -C <dir> checkout HEAD -- plan-ahead.json`, an earlier commit when `HEAD` holds the broken bytes too, and then the goto and resume.
  The proposed "repair it so it parses" was not made, for the reason in the frontmatter.
  `TestValidatePlan_AheadSnapshotRead` is now a table with a row for each error.
  The unverified fact holds on Linux: the rows with a regular file in place of a directory reach both listing errors.
  Other platforms were not checked.
- **F2.**
  `checkPartPlan` takes `anchorPath` and sets the ahead scope through the same `setAheadScope` that `ValidatePlan` uses.
  `TestValidatePart_AheadSnapshots` covers it with the existing `writeSplit`, `writeSplitPart` and `splitPartsFile` helpers.
  The doc comments and `_lym/landing/summary.md` say the part check reads the snapshots; the Parts-Plan-Write prompt still does not.
- **F3.**
  `TestValidatePlan_AheadMemberGlyph` runs `ValidatePlan` over a `plankit.Repo` tree and the real index, before and after the merged mark.
- **F5.**
  `setAheadScope` clears `plan.Ahead` before it honours the skip.
  `TestValidatePlan_AheadSkipDropsScope` covers it.
- **F6.**
  A row of the same table removes the snapshot's plan directory.
- **F7.**
  `TestWire_PlanTableNamesTheAheadSnapshots` in `internal/loomcli/wiring_test.go`.
- **F8.**
  The two prose phrases are gone from the `TestPlanTable` subtest; the commit carries its `Loosened-Check:` line.
- **Change description.**
  Updated for F1, F2 and the new tests; `lym loom validate-description` passes.
- **Gate findings (comment layout).**
  Comments this round added that wrapped mid-sentence or reached the line limit are rewritten as one sentence per line,
  in `internal/loomcli/wiring_test.go` and in `aheadscope_test.go`, `doc.go` and `partcheck.go` of `internal/loomshed`.
  No code changed.

### Red checks (tier0)

Each ran with the covered code broken and failed, and the code was restored afterwards.

- `TestValidatePlan_AheadSnapshotRead`:
  with the way-forward clauses dropped, the record row and both listing rows failed;
  with the not-exist branch dropped, the no-plan-directory row failed.
  After the self-check change, the record row failed again with the earlier-commit clause dropped.
- `TestValidatePart_AheadSnapshots`: the unmerged row failed with the scope call removed from `checkPartPlan`.
- `TestValidatePlan_AheadMemberGlyph`: the unmerged row failed with the resolve-pass exclusion disabled.
- `TestValidatePlan_AheadSkipDropsScope`: failed with the `plan.Ahead = nil` line removed.
- `TestWire_PlanTableNamesTheAheadSnapshots`: failed with the wiring passing no directories.
- `TestPlanTable`, snapshot subtest: failed with the snapshot paragraph rendering nothing.

The last gate run over `internal/loomshed` and `internal/loomcli`, after the comment repair, passed.
`cmd/lym` passed after the self-check changes, and `internal/loomengine` after the F8 change; neither was changed since.

## Self-check

- fix-code-correctness, MEDIUM (`git checkout HEAD` can restore the broken bytes): fixed as proposed by the finding's cited precedent, an earlier-commit fallback.
- fix-consistency, MEDIUM (the new wiring test took the next test's doc comment): fixed as proposed.
- fix-consistency, LOW (`ValidatePart` and `NewPartPlanGate` comments stale): fixed as proposed.
- fix-proposal, MEDIUM (wiring test doc comment): fixed as proposed, same defect as above.
- fix-proposal, LOW (`ValidatePart` comment): fixed as proposed, same defect as above.
- fix-affected-set, MEDIUM (wiring test doc comment): fixed as proposed, same defect as above.

## Disputed

## Deferred

## Rulings
