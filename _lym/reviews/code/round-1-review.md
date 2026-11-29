---
verdict: APPROVED
---

No finding survives consolidation.
Each lens fork (code-correctness, code-affected-set, code-tests, code-scope) returned no finding, and the handler's holistic review found none.

## Holistic review

- **Against the fasit.**
  The board entry asks for `NewIndex` to be removed, its test callers moved to `NewSlottedIndex` with a nil pool and nil progress or to a `_test.go` helper, and the package doc and `NewSlottedIndex`'s doc to stop naming it.
  The diff does each of these.
  Outside `planglyph`, test callers take `NewSlottedIndex(…, nil, "", nil)`.
  `planglyph`'s own tests build the `index` struct from test code over the failing loader.
  `internal/planglyph/doc.go:24` and `internal/planglyph/index.go:20` no longer name `NewIndex`.
- **Loader equivalence, focus 2 and 3.**
  At base, `NewIndex` built `index{matcher, loader: defaultTypesLoader}`.
  In packages other than `planglyph` that loader was `goListLoader{timeout: typesLoadTimeout}`.
  In `planglyph`'s test binary, `TestMain` swapped it to `failingTypesLoader{}` for every tier, since `testmain_test.go` carries no build tag.
  `NewSlottedIndex` with nil slots builds `goListLoader{timeout: typesLoadTimeout, progress: nil}`, and `Progress.Report` drops a nil callback (`internal/planindex/planindex.go:85`), so tests outside `planglyph` run the same loader as before.
  Inside `planglyph`, the variable now starts as `failingTypesLoader{}` (`internal/planglyph/testmain_test.go:25`), and every reader reads it inside a test body.
  No untagged test starts spawning go list.
- **PATTERN fit.**
  `PATTERN-test-only-code`: the only reader left of `defaultTypesLoader` is test code, and it now lives in a `_test.go` file.
  The production files keep no function that only tests reach.
  `PATTERN-test-stand-ins`: `failingTypesLoader` stands in for the go list subprocess, a boundary outside the repository, and the diff leaves it as it was at base.
- **Doc comment, focus 1.**
  Each statement of `NewSlottedIndex`'s comment holds against `index.go`:
  `ValidateFormat` and `ValidateRework` run `CheckCardFabricReference`, `ValidateDispatch` does not, and nil slots skips the slot branch.
  The forwarding sentence is as loose as it was at base, carried over word for word, and states no false contract.
- **Stale mentions, focus 4.**
  The only remaining mentions of `planglyph.NewIndex` are in `docs/research/no-fake-other-modules/webster-shed.md`.
  That file is a point-in-time survey record, and the change description names it as kept on purpose.
  The `unslotted` hits elsewhere in the tree describe gate-slot runs and are unrelated.
- **Change description, focus 5.**
  Every claim in `_lym/landing/summary.md` matches the diff.
  The door is `two-way`: the diff removes an exported function that nothing in production called, and changes no record or board format, no config meaning, no stored data and nothing pushed outward.
  The blast radius is `tests`: the production behaviour is unchanged, and test construction is the only thing the diff can break.
- **Commits.**
  Neither commit carries a trailer, and none is owed.
  The claim in `5b0f3f33c` that the nil-pool call "builds the same unslotted go list loader" holds, as shown above.

## Rejected

- The forwarding sentence of `NewSlottedIndex`'s doc comment is loose, because `ValidateFormat` forwards to `validateFormatAfter` and `ValidateDispatch` adds findings of its own. Rejected: code-correctness raised this as a note, not a finding, the wording is unchanged from base, and no reader is misled about the contract.
