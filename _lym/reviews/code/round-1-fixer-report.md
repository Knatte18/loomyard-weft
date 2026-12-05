---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: The proposed inline `row, ok := plan.Row()` in `deriveDotnetScope` became a small helper `planLanguageName` beside it, because the first inline edit did not apply; the printed result is the same as proposed.
---

## Changes

- F1 (`732440b39`, `fb201309a`): the plan kind descriptions now cover the plan checks and the card-target seeding a test scoper reads.
  Reworded in `internal/planparser/plankind.go` (file header and `planKind` doc), `docs/languages.md` (`kind` bullet),
  and the twins the review did not name: `kind()` in `internal/planparser/glyphref.go`, and `PlanKind` and `Kind` in `internal/langtable/langtable.go`.
- F2 (`ce5f0dedf`): the whole-scope fallback line in `internal/gatecli/scopekind.go` prints the plan's resolved row name through `planLanguageName`, falling back to `plan.Language` when no row resolves.
- No test added or changed, so no red-check applies.
  `lym gate test ./internal/gatecli ./internal/planparser` passed (tier0, 1826 passed, 0 failed); lint-comments passes.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: LOW, twin descriptions in `internal/langtable/langtable.go:123` and `:361`; fixed. LOW, `plankind_test.go:1` header unchecked by the fork; read it, it describes registry coverage and needs no change; no change.
- fix-proposal: reported, no findings.
- fix-affected-set: LOW, same `langtable.go` twins as fix-consistency; fixed (duplicate). `doc.go:122` left as is, since it is generic and stays accurate.

## Disputed

None.

## Deferred

None.

## Rulings

None.
