```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking that the F1/F2 change set agrees with its siblings, docs and cross-references.

**Sets left unchecked:** none.
- **F1:** the green rule is stated in the `fixScopeRules` string, its doc comment and `doc.go`, and all three were updated. My greps of the burler packages and `contracts/` found no other statement of it. `_lym/landing/summary.md` also states it (finding 1).
- **F2:** the two added assertions and their doc-comment line are gone. `_lym/landing/summary.md` still describes them (finding 1).

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, the change description, was left unchanged and now disagrees with both fixes.
   - Line 29 says "`TestComposePrompt_FixScope` asserts that the rendered source-scope rules carry the pathspec commit form and the `--guards` gate call." F2 removed both assertions, so this is now false.
   - Line 18 says "Green means a `lym gate test --guards` call over the packages the fix changed passes." F1 replaced that rule: no target is named when no Go package changed or the scoper is not `go`.
   - An edit there needs `lym loom validate-description` afterwards.

2. **LOW**: `internal/burlerengine/prompt.go`, the doc comment of `fixScopeRules`, and the matching bullet in `internal/burlerengine/doc.go`.
   - Both now say "Green is a gate call that also runs the repository's guard tests", then cover the case where "the hub's scoper is not `go`".
   - In that case `--guards` is refused (`internal/gatecli/doc.go:434`) and the prompt says to run without it, so no guard step is asked for. The first sentence is false for the case the second one adds.

3. **LOW**: `internal/burlerengine/prompt.go`, the rendered green sentence.
   - The new clause "so the call takes the scope its diff computes:" now leads into "`--guards` also runs the repository's guard tests outside those packages".
   - The colon presents the guard rationale as an explanation of the computed scope, which it isn't.
   - "Those packages" has no referent in the no-target case.
   - Ending the sentence after "computes" and starting the `--guards` sentence with "outside the changed packages" would fix it.

**Tool calls**
- Grep for the green-rule phrasings across the repo: my context held only the burlerengine hits.
- Grep for `fix-scope` and `fixScopeRules` users: the sibling recipes and callers were not in context.
- Grep of `contracts/` and the burler packages for other green or commit rules, and for static-prose assertions: neither was in context.
- Grep of `_lym/landing/summary.md`: the change description had not been read.

I created no throwaway repositories.
