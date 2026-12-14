```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out.

**Findings**

1. **LOW** — F5 change (`rustVisibilityEnd` called from `rustRenameDeclaration` in `internal/planglyph/handle.go`): no test fails if the visibility skip is removed, because the fix took the review's "a test row is optional".
   - **Concrete case:** replace `searchFrom` with `rustAttributesEnd(sym.Signature)` alone. `pub(in crate::add) fn add` renamed to `put` again yields `pub(in crate::put) fn add`, and so a wrong canonical handle in the plan record.
   - **Why nothing catches it:** `TestRustAttributesEnd` never calls `rustVisibilityEnd`. None of the `TestGlyphChain_Rust` rename row names in the gate log mentions a visibility path; I did not read the fixture.
   - **Rubric:** this meets the "broke, lands a corrupt record, no test catches it" exception. A row pinning the head that the review gives would close it.

2. **LOW** — F3 change (`_lym/landing/summary.md`, `## Merge danger`): the new **Formatters** bullet says every formatter kind now skips `testdata`, but the Merge danger section was left as it was.
   - It names only the quarry bump and the Rust alphabet, with `**Blast radius:** plans`.
   - The formatter change alters the format step for every language (Python, TypeScript, C# and Rust fixtures), not only plans. The review's proposal asked for the two bullets alone and missed this.

I built no breaking case for the other proposals:

- **F1:** no other doc I searched still says the skip is Go-only.
- **F2:** the preamble and index additions hold.
- **F4:** counting `/*` and `*/` depth matches Rust's nesting, and the TypeScript skipper is unaffected.
- **F5 logic:** the `pub` prefix check cannot misfire on a longer identifier such as `public(`, since it then finds no `(` after `pub`.

No throwaway repositories created.

Tool calls:
- `git grep` for testdata formatting claims outside `internal/sourceformat`, and for blast-radius handling: my context had only searched `docs/*.md`, `contracts` and `sourceformat`.
