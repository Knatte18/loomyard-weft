```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set for consistency with sibling texts and sets (lens fix-code-consistency).

Findings:

- **LOW** — `contracts/stencils/jobtexts_test.go:176`, the doc comment of `jobPhraseSentences`. It says the function returns each sentence "that holds one of phrases, matched case-insensitively". Finding F4 settled that the matching holds only for lower-case phrases, because the sentence is lower-cased and the phrase is not. The `phrases` field comment now says so, but this twin still claims case-insensitive matching with no lower-case condition. A reader of this function is told the opposite of the contract the fix states. `contracts/stencils/stencils.go:1435` (`editRulePhrases`) has the same wording, but its phrases are all lower case, so it is accurate there.

No other findings.

Sets checked:
- **F2 (carrier lists):** the only other carrier list is `internal/heddleengine/placement-rules.md:21`, which already names the fragment. `internal/specverb/doc.go:2` is not a carrier list. The fix covers the set.
- **F1, F3:** both edits sit in `pattern/PATTERN-one-job-text.md` only, and no sibling holds a twin.
- **F5:** no other copy of the garbled phrase turned up.

Unchecked: F3's claim that the PATTERN.md overview line stays under its headroom line. I left it unchecked because the overview was not changed.

Tool calls:
1. grep for "a spec under `contracts/specs`", to find other carrier lists. My context held only the one file.
2. grep for "fragment" in `placement-rules.md`, to confirm it already names the fragment as a carrier. My context did not hold that file.
3. grep for "case-insensitive" across `contracts/stencils` and `pattern`, to find twins of the F4 claim. My context did not hold them.
4. grep in `internal/specverb/doc.go`, to see whether it lists carriers. My context did not hold it.

I created no throwaway repositories.
