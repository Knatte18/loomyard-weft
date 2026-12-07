```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal's Work points in the board entry.

**Decisions.** The record has no `Added after Discussion` entries and its other sections are empty, so the decisions are the four Work points of the Goal:
- W1: replace every "C#, else Go" branch in `internal/planglyph` with per-alphabet behaviour (owner, interface method, re-sign naming and minting, rejected-handle wording), with Go, C# and Python each stating their own.
- W2: an alphabet without behaviour is never handled as Go, and a test over the language table pins this.
- W3: a language with no alphabet stays fully supported. Cards name files by path, the plan gate runs only file-level checks, and the scope guard and test scoper read those paths. Every path in planglyph and planparser honours this, and no file-only plan reaches a Go branch.
- W4: the known-gap rows of `TestGlyphChain_Python` become clean rows, and one broad file-only chain test is added.

**Per change:**
- C1, the `alphabetCodes` registry and lookups: `alphabet.go`; `handle.go` (`renameDeclSource` split into per-alphabet functions, `CanonicalizeHandles` owner and name-failure way, `createDeclarationLanguage` → `createHandleGlyph`); `resign.go` (`nameResigns` owner, `csharpResignAccepted`, `resignHeadMismatch` way); `plangate.go` `isInterfaceMethod`; `create.go` caller. Traces to W1.
- C2, the C# language test dropped from `mintedResignIDs`, `resignCollisionFindings` and `RebindResigns` (`resign.go:141-147,188-192,308-313`). Traces to W1, since these are the same C#-specific branches on glyph language. Under Go and Python, `resignNamesTarget` makes the minted id equal the target, so the result is unchanged.
- C3, `alphabet_test.go` `TestAlphabetCodes_CoverEveryTableAlphabet` and the panic in `codeOf`. Traces to W2.
- C4, the `none` plan kind seeding C# and Python (`plankind.go:24`, the `csharpseed.go` and `pythonseed.go` comments, a new row in each seed test, the `planparser/doc.go` line). Traces to W3 ("the test scoper read[s] those paths"). Before this, a `none` plan seeded nothing, so a `--card` scope ran whole.
- C5, the `TestGlyphChain_Python` rows (`glyphchain_python_test.go`): four known-gap rows made clean and the `gap` field removed. Traces to W4. The added row "a method re-signed with a head that renames it is resign-head-mismatch" is forced by C1: the old gap row was the only Python check of resign-head-mismatch on a method, and C1 made that row clean.
- C6, `glyphchain_fileonly_test.go` `TestGlyphChain_FileOnly`. Traces to W4's broad file-only test, and it also pins W3's file-level-only behaviour.
- C7, docs and rules: the `docs/languages.md` plan row and the new `alphabetCodes` paragraph, the `pattern/PATTERN-language-table.md` bullet, and the `internal/planglyph/doc.go` paragraph. Forced by C1, C3 and C4, which leave the language-table registries list and the plan-kind docs stale.
- C8, the `status_enforcement_test.go` allowlist keys renamed to the three new rename-declaration functions. Forced by C1's split of `renameDeclSource`.

**Per decision:**
- W1: built by C1 and C2. No branch of the form `Lang == glyph.CSharp` / `!= glyph.CSharp` remains in planglyph. The one left, `repo.go:130` `g.Lang == glyph.Go`, is a Go-only `_test` package-directory fallback and does not route other languages into Go.
- W2: built by C3.
- W3: built by C4 and pinned by C6. planparser's path readers already honour a `none` plan: `refUnit` (`targetdirs.go:392-404`) parses a glyph only when `planLanguage` is ok, and otherwise returns the raw path. `ParseRef` refuses under `none` (`glyphref.go:22-25`), and `CanonicalizeHandles` and `BindHandles` return early on `!plan.GlyphLanguage()`. No file-only path reaches a Go branch.
- W4: built by C5 and C6.

**Findings:** none. Every change traces to a Work point or is forced by one that does, and every Work point is built.

No throwaway repositories created.

Tool calls:
1. Read `refUnit` in `internal/planparser/targetdirs.go` and the opening of the language-mismatch check in `validate.go`, to confirm W3's "no file-only plan reaches a Go branch" in planparser. The manifest covered `RefFile` but not its helper `refUnit`.
