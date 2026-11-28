```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F4 change set against its surroundings.

1. **LOW.** Changed text: the `internal/stopclass/doc.go` edit for F4, which deleted "The orch relays to the operator every halt it does not settle."
   - **Summary:** the twin of the deleted sentence remains in `internal/stopclass/stopclass.go`.
   - **Evidence:** the `LevelOff` comment still reads "LevelOff relays to the operator every halt the orch does not settle." It states the orch's relay, which F4 removed from the package doc.
   - **Counterpoint:** F4's rule (`PATTERN-code-conventions`) governs `doc.go` only, and this sentence is the only description of what the level means. Keeping it is defensible.

2. **LOW.** Changed text: the file header of `internal/stopclass/stopclass_test.go`.
   - **Summary:** the reflowed header breaks its one sentence at a list comma.
   - **Evidence:** line 1 ends "…and Settle's reading order," and line 2 is "and the strings of the levels and verdicts." The prose line-break rule says a comma and conjunction joining a list item is no break point, and an over-long sentence with no valid break is rewritten as two or more sentences. The preceding commit, `99f3d33eb`, reflowed this package's comments for the same kind of rule.

The rest agrees:
- A grep outside the package finds no other text repeating the removed PATTERN reader list.
- The `PATTERN-leaf-packages` entry still matches the package doc.
- The new `export_test.go` matches its use in `TestSettle_TableRows`.
- "its caller judges the rest" does not contradict the "orch classifies" class comments in `stopclass.go`, since classifying a stop is a different act from judging the uncounted operator cases.

Tool calls:
- `git grep` with `:!_lym` over the repo: looking for outside references, which my context lacked. It failed on the pathspec syntax.
- `git grep` with `:(exclude)internal/stopclass`: the same search with valid syntax.
