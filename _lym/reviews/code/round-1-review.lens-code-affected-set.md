```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what reads it and whether the diff leaves any of those readers wrong.

**Per change, the affected set:**

1. **`createDeclarationLanguage` → `createHandleGlyph`; the rejected-body wording changes from "is not a C# glyph" to "is not a %s glyph" (which now renders `csharp`).**
   - Callers: `handle.go` `CanonicalizeHandles` and `create.go:108` `createHandleResults`. Both are updated.
   - Readers of the old text: no test, doc or stencil asserts it.
   - Covered.
2. **`renameDeclSource` split into `goRenameDeclaration`, `pythonRenameDeclaration` and `csharpRenameDeclaration`.**
   - `status_enforcement_test.go` allowlist: updated, and the stale `renameDeclSource` key is removed.
   - `internal/planparser/handle.go:180` comment ("renameDeclSource takes the derived declaration's Unit from the old side"): still true.
   - `handle_test.go:425` comment: still true.
   - `docs/research` mentions are historical bench data, not subjects.
   - Covered.
3. **`isInterfaceMethod` now asks the alphabet's code, and `resignAccepted` is folded into the registry.**
   - Callers: `plangate.go:92` for the first and `resign.go:82` for the second. No other reader.
   - No doc or stencil names resign-interface-method outside `docs/research`.
   - Covered.
4. **The C# test in `mintedResignIDs`, `resignCollisionFindings` and `RebindResigns` is dropped.**
   - Readers: `planglyph.go:323` and `batcher/boundary.go` (which reads `ResignsMembers` and is unchanged).
   - Behaviour is the same, because Go and Python accept only `id == target`.
   - Covered.
5. **The `none` plan kind now seeds the C# and Python scopers (`plankind.go`).**
   - Readers: `gatecli/scopekind.go:101,129`, whose fallback messages are reached less often now, and `gatecli/doc.go:217,236`, whose "such as a Go plan" examples stay true.
   - `planparser/doc.go` gains a line; `docs/languages.md:114` is updated; the `csharpseed`/`pythonseed` docs and tests gain rows.
   - `Plan.kind()` (`glyphref.go:81-85`) also maps a language that names no row to `none`, so such a plan now seeds too. `checkLanguageRecognized` refuses those plans first, so nothing reaches this path.
   - Covered.
6. **New `alphabetCodes` registry.**
   - `docs/languages.md` and the `pattern/PATTERN-language-table.md` background are updated, and the tier0 test is added.
   - The one-line `PATTERN-language-table` entry in `PATTERN.md` is not updated (see finding 1).
7. **Commit messages.**
   - The `Root-Cause:` trailer on 739669985 names the C#-else-Go branches the diff removes.
   - No `Pattern-Departure:` or `Loosened-Check:` trailers.
   - Covered.
8. **Declared PATTERN changes.** The directive declares none, so there is nothing to check.

**Findings:**

1. **LOW — consistency — `PATTERN.md:6`.** The `PATTERN-language-table` one-line summary still reads "code only behind a kind a row names, one registry per concern, each covering every kind its concern declares". The diff's new background bullet (`pattern/PATTERN-language-table.md:38-40`) adds a registry keyed by glyph alphabet, not by a kind a row names. The summary agents read no longer states the rule the background now holds.
   - Evidence: `PATTERN.md:6`; `pattern/PATTERN-language-table.md:38-40`.
   - Fix: extend the `PATTERN.md` summary to say glyph-check code is keyed by the row's glyph alphabet in `alphabetCodes`.

**Tool calls:**
1. A grep across `internal`, `docs`, `pattern` and `PATTERN.md` for the old wording, the removed symbols and the `none`-kind readers. My context had only the definitions, not every reader.
2. Gatecli and planparser tests and docs that assert the seed fallback, plus `extraRowTable` and `planparser/doc.go`. Needed to check that no test or doc pins the old `none` seeding.
3. Docs, stencils and specs naming resign-interface-method or `none` `--card` behaviour. Needed for the stencil and doc wording check.

I created no throwaway repositories.
