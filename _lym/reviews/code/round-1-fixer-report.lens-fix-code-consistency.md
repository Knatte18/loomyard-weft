```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the change set agrees with its surroundings and covers each finding's whole set (fix-code-consistency).

**Sets left unchecked**
- F2: the callers that still take only a self glyph's first reading were listed, not traced one by one (`planglyph.go:411`, `plangate.go:58`, `redundancy.go`, `targetdirs.go`, the create and rename unions in `validate.go`). The review's `fix` named only `checkPathMissing` and `selfGlyphsHold`.
- F1, F3, F6, F9, F10: their premises are not sets, so I ran no search of their own for them.
- F7, F8, F11, F12, F13: searched. I found no production text left behind. A few `batcher` test names still say "the plan's language cannot parse", but their cases still hold.

**Findings**

1. **MEDIUM**: F4, `nameResigns` in `internal/planglyph/resign.go`. A re-sign arrow can now be accepted under a later reading, but `Plan.ResignsMember` still judges it by the first one.
   - In the new test's shape (a `python` plan naming a `.py` and a `.cs` file), `ResignsMember` (`internal/planparser/reflanguage.go`) takes `ParseRef`'s Python reading and answers false for the C# member.
   - `internal/batcher/boundary.go:59` then does not treat the arrow as a re-sign, although the same arrow can mint a new C# id.
   - Before the fix this arrow was refused as `resign-head-mismatch`, so no accepted plan reached that path.
   - The `csharp` plan reads it as C# and answers true, so the result still depends on the language the plan names.

2. **LOW**: F2, the `path-missing` entry in `contracts/specs/loom-plan-checks-spec.md`. It still says the check fires on "a path or self glyph absent from disk and not created by a card".
   - It does not mention that a dotted self glyph read as a namespace or module, beside its card's source file, is now skipped in every plan language.
   - `loom-plan-spec.md` was updated to say so; this entry was not.

Tool calls:
- Grep for one-language and `gate.scoper` wording (F7, F8, F11, F12): my context held only the sites the fixer had grepped.
- Grep for "plan's language/alphabet" wording (F13): the rest of the set was not in context.
- Grep of `contracts/specs`, the stencils and `docs/languages.md` for the changed ref and mismatch rules: only `loom-plan-spec.md` had been read.
- Grep of `ParseRef`, `ResignsMember` and `diskPathForRef` callers (F2, F4): the caller list was not in context.
- Read the mismatch and `path-missing` entries of `loom-plan-checks-spec.md`: their text was not in context.

I created no throwaway repositories.
