---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

F2 is a `decision`-class finding held by the parent, so it is neither fixed nor reported here.

## Changes

- F1 (`9275205f5`): `runKeyLints` prints a stderr line when a key lists `comments` and the extension list is empty.
  `lym loom lint-comments` adds a `linted` field to its clean answer when it read no file, and its doc comment and Long help say so.
- F3: `_lym/landing/summary.md` says `**Door:** one-way` and its Comment lint part names the changed effect.
  `lym loom validate-description` passes. The file lies under `_lym`, so it is not committed.
- F4 (`bdd563462`): `TestConfig_LanguageRowReads` gains a `wantCommentExtensions` column and a `python` row.
  Red-check: with `CommentLintExtensions` stubbed to return nil, `lym gate test ./internal/gateslot -- -run TestConfig_LanguageRowReads` failed on the `go` row (`CommentLintExtensions() = []; want [".go"]`).
  The restore left `git diff` empty for `language.go`.
- F5 (`174125db4`): `cardHint` passes an empty module path when `GateConfig` fails, and its doc comment says so.
- F6 (`16114df96`): the `internal/impactset/` exemption's Why names both go.mod reads.
  `summary.md` notes that the budget re-run and the empty-tier check are reached only under a go-json tier counter.
- F7 (`9e944d651`, `f349e2738`): `docs/overview.md`, the Lint steps section of `internal/gatecli/doc.go` and `internal/gateslot/template.yaml` state the row gating.
- Self-check wording fix: `doc.go` now says "On any other hub", and `summary.md`'s Tests section lists the new `TestConfig_LanguageRowReads` rows.

`lym gate test` over the five changed packages passed, and `lym loom lint-comments --base` is clean.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: reported; one LOW-or-below wording note on `doc.go` ("such a hub" was ambiguous), fixed; one note that `summary.md`'s Tests section omitted the new rows, fixed.
- fix-proposal: reported, no findings.
- fix-affected-set: reported, no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
