```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set, covering what the diff's changes force outside the lines it touches.

**Per change, the set found:**
- **`pythonOwner` renamed to `dottedOwner`, `pythonRenameDeclaration` renamed to `headRenameDeclaration`.** Covered.
  - Callers: `alphabet.go`'s Python and TypeScript entries and `handle.go:142`.
  - Status allowlist: `status_enforcement_test.go:80` is updated.
  - A search of the whole tree outside `.lym`, `_lym` and `.git` finds no reference to either old name.
- **`glyph.TypeScript` entry in `alphabetCodes`.** Covered.
  - Every reader goes through `codeOf`: `handle.go:89,317,361,466`, `resign.go:52,82,114`, `plangate.go:128` and `scope.go:217`.
  - The alphabet scan's `scannedAlphabets` gains `TypeScript` (`alphabetscan_enforcement_test.go:31`).
  - `pattern/PATTERN-language-table.md`'s "Glyph alphabets" rule needs no change: only `alphabet.go` names the constant, and it is exempt.
  - `docs/languages.md:136-139`, on a new alphabet's entry, still holds.
- **`typescript` row's `plan.glyph_alphabet: typescript` (`languages.yaml`).** Covered, with one doc line left stale.
  - `langtable_test.go:109` is updated. `langtable_test.go:125` (`PlanLanguages`) still holds, since the alphabet's name equals the row's.
  - `gateslot/tiers.go:762` renders `language: typescript` either way.
  - `loomshed/citations.go:201` now counts a `.ts` member glyph as a citation, which is the intended effect.
  - `planglyph/languagemismatch.go:34` and `planparser/validate.go:170-185` (`checkLanguageMismatch`) now run on TypeScript plans the same way they run on Python plans.
  - No `_test.go` outside the diff assumes a TypeScript plan has no glyph checks. The `typescript` uses in the farm, red-first, lenses and langtable gate tests are unrelated to plans.
  - `docs/languages.md:60-63` and `:122` and `docs/typescript-hub.md:27` are updated.
  - `docs/overview.md:1223` and `internal/gateslot/template.yaml:53` are generic and still hold.
  - **Not covered:** `internal/planparser/doc.go:139` (see finding F1).
- **quarry pin v0.5.0 → v0.6.0 (`go.mod`, `go.sum`).** Covered. `go.sum` and the `tree-sitter-typescript` indirect requirement land together. No lym doc quotes the quarry version except a research report's historical text.
- **Seed test row renamed and widened (`seed_test.go:154`).** Self-contained; no other reader.
- **Commit messages and departures.** None of the 3 commits carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. No assertion is loosened: the langtable row's expected value changes along with the yaml.
- **Declared PATTERN changes.** None declared; nothing to check.
- **Stencil wording.** No stencil is changed or affected; no stencil mentions TypeScript plans.

**Findings:**

- **F1 — LOW, consistency, `internal/planparser/doc.go:139`.**
  - **Summary:** the package doc's none-kind paragraph still says a hub whose kind is none seeds the cards "by path". With the `typescript` alphabet set, a TypeScript plan on a TypeScript hub now seeds through `seedByPath` from glyphs and `plan:` handles too.
  - **Evidence:** `seed.go:65-69` documents "So does a glyph or `plan:` handle whose unit is a source file of hub's row". `docs/languages.md:122` and `docs/typescript-hub.md:27` (both in the diff) say "by path or by a glyph". The diff edits the line above (`doc.go:138`) but leaves `doc.go:139` reading "or by path on a hub whose kind is none too".
  - **Fix:** change `doc.go:139` to say the cards seed "by path or by a glyph whose unit is a source file of the hub's row" on a hub whose kind is none too.

Tool calls (5 of 6):
1. Grepped for the old helper names and for two-alphabet lists: the manifest had no repository-wide search for leftover references.
2. Grepped for TypeScript and no-alphabet mentions in docs, stencils and pattern files: the manifest held no doc-wide search.
3. Read the TypeScript mentions in `template.yaml`, `overview.md` and `gate-farm.md`, and the tsa-quarry study's preamble: to check for stale plan or glyph wording and whether this change acts on that study (it does not).
4. Grepped the tests that use `typescript` as a plan language or row: to find assertions the new alphabet makes stale.
5. Read `internal/planparser/doc.go:100-145` and `planglyph/doc.go`'s check list: the manifest held only the diff hunk of `doc.go`, not the paragraph around it.

No throwaway repository was created.
