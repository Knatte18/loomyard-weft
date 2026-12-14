```yaml
lens: fix-code-correctness
outcome: reported
```

Checking the fix's changed code for correctness (lens `fix-code-correctness`).

no findings

- `boltWith` now returns `(hub, bolt)`, and its one call site and both return paths were updated. `TestForAgent_FillsTheGitShimDir` builds its own Bolt directory, so the change doesn't reach it.
- The `boltLinked` case still works, because `linkToCommonDir` gets an existing `bolt` directory. The `outsideHub` case blanks `bolt` and expects no values, so the unused `hub` has no effect. A failed `os.Mkdir` stops the subtest through its own `t`.
- With the `hub_dir` fill broken to `boltDir`, `TestForAgent/SetsTheHubThatHoldsTheBolt` failed. The `git diff` taken after the restore showed only the test file, and the only later change there was a comment rewrap.
- The `docs/overview.md` wording agrees with the `hub-dir` grant (`[read]` alone) and the policy header.

No extra tool calls, and no throwaway repositories created.
