```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the F1–F4 fixes.

Findings left unchecked: none.

no findings

- F1: all `Level` and `Verdict` constants have a literal row in the new test.
- F2: the table-test rows match the keys of `table`, and the new two-way check holds that.
- F3: the search found no other copy of the readers claim.
- F4: the three `doc.go` sites the review named are changed.
  `stopclass.go` comments still mention the orch, dobby and tackler (for example `LevelOff`, line 54). They fall outside the `doc.go` rule the finding rests on, and the fix did not make them worse.

Tool calls:
1. `grep` of `internal/stopclass` for mentions of other actors: my context had not searched the package for F4's set.
2. `grep` of the repository for `stopclass` and "settlement table": my context had no repository-wide search for F3 twins.
