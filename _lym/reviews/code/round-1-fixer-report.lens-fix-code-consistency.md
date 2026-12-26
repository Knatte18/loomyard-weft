```yaml
lens: fix-code-consistency
outcome: reported
```

**Task:** check that the fix's change set agrees with its surroundings and covers every member of each finding's set.

**Sets left unchecked:** none. I reran the F1, F2 and F3 searches, and none of them turned up a code, stencil, PATTERN or doc member left stale.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, the change description, still describes the measurement rule as left out, which F1's fix removed. It was not updated in this change set.
   - Line 4: "It now leaves out three passages when the run's config, its entry's labels and the hub's test tiers rule their case out."
   - Line 9, table row: "Rule on gate measurement calls | the run writes no report, each type label of the entry is `bug`, `enhancement` or `feature`, and it has no `gate` label".
   - Lines 27 and 29 ("A study keeps the measurement rule", "Unknown means keep. The measurement rule also stays when…") present keeping it as the exception.
   - Line 32: "An entry labelled only as a change, with no `gate` label, that still asks for gate measurements gets no measurement rule."
   - Line 17 is a row of a prompt word-count table (`7,820 | 7,220` for a study). I did not read the whole table. Any row for a change entry that was counted without the measurement rule is now wrong too.
   - Line 45 says the rules are covered by "new rows in `TestDarnSpec`". Some of those rows were dropped, though the sentence still holds for the rest.
   - Fix it, then run `lym loom validate-description`.

**Tool calls**
1. `git grep` for conditional-measurement wording and the removed symbols: the fixer's earlier search covered only some directories, and its output was truncated.
2. `git grep` for texts listing counter declaration facts (F2): no repo-wide search was in context.
3. `git grep` for texts on the loosened-check and test-economy fragments (F3): no repo-wide search was in context.
4. `grep` of `_lym/landing/summary.md` and the types in `internal/boardengine/template.yaml`: neither file was in context.

I created no throwaway repository.
