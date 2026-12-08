```yaml
lens: fix-affected-set
outcome: reported
```

Task: re-run each set-shaped finding's search and check the fix covers every member.

Unchecked findings: none.

- **F1:** the set is every reader that ends a section or entry at a heading. Those readers detect headings with a `## ` prefix, a `### ` prefix or `isHeadingLine`. The new check uses `isHeadingLine`, which covers `#` through `######` followed by a space with no indent, so it catches every heading any of those readers acts on.
- **F2:** the set is every route by which an `AppendDecisions` error reaches a refusal. There is one production caller, `decision.go:1831`. The amendment path reaches the new `errors.Is` case because `rollBackAppend` returns `""` when it succeeds. The in-process ahead-align call (`aheadwiring.go:128`) goes through the same `decisionVerb`. The new way-forward text says "in the decision or rationale" rather than naming flags, so it also fits `--from` and ahead-align entries.
- **F3:** the set is every site that trims decision or rationale text before it is written. `insertDecision` is the only writer. loomcli passes `entry.Decision` and `input.decision` through untrimmed (`decision.go:232`, `decision.go:1166`).
- **F4:** the set is every site that runs the fence check. `checkMultiLineText` is the only one, and it returns early for one-line text.

no findings

Tool calls:
1. Grepped the heading detectors in discussionparser's readers, because my context held only `identity.go` and `append.go`.
2. Grepped every caller and fake of `AppendDecisions` and `deps.append`, and every mention of the sentinel, because my context lacked the repo-wide call sites.
3. Read `rollBackAppend` and the ahead-align call path, because my context lacked those spans of `decision.go` and `aheadwiring.go`.
