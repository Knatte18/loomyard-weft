```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fix covers every member of each set-based finding.

Findings left unchecked: none. F1, F7 and F2 were searched again. F6's set (every `What`/`Why` print in `writeDigestGroup`) was checked from context, and all of them pass through `joinLines`. F3, F4 and F5 name single sites, and `BoardTasks` has one caller in context.

no findings

- F1: the fix removed the digest's new literals. The remaining `[operator]` literals in `internal/dobbyengine/severe.go:31` and `internal/slackcli/hook.go:39` predate this change and are outside the fix's scope.
- F2: the post forms in `contracts/orchrole` (`severe halt &lt;slug&gt; [&lt;key&gt;]:`, `held &lt;slug&gt;:`, `split ready &lt;slug&gt;:`, `merge ready &lt;slug&gt;:`) are all handled by taking the first word after the phrase and trimming the colon.
- F7: the search for report verb lists showed no further list that needed the fix.

Tool calls (3 of 6):
- `git grep` for the marker and wait literals in non-test Go: my context held only the narrower marker search.
- `git grep` for report verb lists: my context did not hold a repo-wide search for lists omitting `digest`.
- `git grep` for the operator post forms in `contracts` and `internal`: my context held only the line numbers cited by the review.

No throwaway repositories were created.
