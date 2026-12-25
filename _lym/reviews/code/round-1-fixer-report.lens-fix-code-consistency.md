```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of commit `e5402d8f9` (F1: the study's preamble and index entry).

Unchecked sets: none.

no findings

- The preamble and the `Outcome:` line in `docs/research/README.md` carry the same new text, as the review's fix asks. A search of the `.md` and `.go` files found no other place that states this study's status (`_lym` and scratch directories excluded).
- "The hub view's two restart tests now hold their port across a restart" agrees with `46e22be38`: both restart subtests of `TestRun` in `internal/hubview/run_test.go` set `Options.Listen` from `newHeldPorts`.
- The mentions of the two tests in the report's body are left as they were, as `PATTERN-research-preamble` requires.

Tool calls:
1. Searched the repository for references to the study and the two tests; my context held only the README entry and the report.
2. Read the test diff and message of `46e22be38`; my context held only the review's description of it, which I needed to check the "two restart tests" claim.

No throwaway repositories created.
