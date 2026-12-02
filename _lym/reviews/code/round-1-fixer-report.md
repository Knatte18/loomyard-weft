---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1: the subtest `created with no declaration head` in `TestCanonicalizeHandles_RenameOldAheadCreated` (`internal/planglyph/handle_test.go`) no longer hand-writes an `AheadScope`.
  It parses a dependency card holding a glyph Create target and a Rename pair with a handle New side, and sets `plan.Ahead` from `planparser.AheadCreates`.
  The depending plan renames both members, and the subtest asserts two `rename-old-unresolved` findings that each carry "rename it once that dependency merges".
  Commit: `planglyph: fix F1`.
- F2: the `fileUnitRuleApplies` doc comment (`internal/planparser/handle.go`) now says the Unit comes from the old side, as resolved in the tree or as a dependency's snapshot plan declares it.
  Commit: `planparser: fix F2`.
- Red-check of F1: I made the `plan.Ahead.Creates(oldRef)` branch of `renameOldSymbol` never fire (`else if false && ...`).
  `TestCanonicalizeHandles_RenameOldAheadCreated/created_with_no_declaration_head` then failed, with both findings carrying the generic "did not resolve found" detail.
  I restored the line, and `git diff` showed only the intended test change.
- Self-check follow-ups: the twin comment in `handleClaims` (`internal/planparser/handle.go`) and the doc comment of the F1 test now name both sources of the old side.
  Commit: `planparser: fix self-check`.
  Tier0 gate over `./internal/planglyph` and `./internal/planparser` passed, 0 failed.

- Gate repair: the comment gate refused four lines I wrote or reflowed, so no test ran.
  I broke the `handleClaims` and `fileUnitRuleApplies` doc paragraphs (`internal/planparser/handle.go`) and the F1 test's doc comment (`internal/planglyph/handle_test.go`) at sentence boundaries, each line under 120 characters.
  Tier0 then passed again, 0 failed.
  Commit: `planparser: break the rewritten comments at sentence boundaries`.
- Second gate repair: the gate still flagged four lines in `internal/planparser/handle.go` that broke mid-sentence.
  I rewrote those sentences as shorter ones, each ending its line.
  Tier0 passed again, 0 failed.
  Commit: `planparser: end each rewritten comment line at a sentence boundary`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: `handleClaims` doc still said "RESOLVED old side" — fixed.
- fix-consistency, LOW: the F1 test's doc comment named only the Create case — fixed.
- fix-proposal: no findings.
- fix-affected-set, LOW: same stale wording in `handleClaims` as fix-consistency's first finding — merged, fixed.
  It found no other hand-written `AheadScope` in the rename path.

## Disputed

None.

## Deferred

None.

## Rulings

None.
