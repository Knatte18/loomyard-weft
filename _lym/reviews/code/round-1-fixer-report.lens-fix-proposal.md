```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1, F2 and F3 as the fixer applied them.

Findings: none.

Checks, per finding:
- **F1 (precondition guard).**
  - The guard is `pathExists(fabricengine.WorktreePath(h.Location, "armed"))`, placed before `wireForHub`. `pathExists` is in package `battencli` (`lifecycle_integration_test.go:238`), and `beamfork_integration_test.go` is in the same package, so the identifier is visible.
  - In the full run the preceding subtest creates `armed`, so the guard passes. The gate's full-package run passed.
  - Run alone, the red-check failed with the guard's own message at `beamfork_integration_test.go:147`. That is the intended failure, and it names the missing precondition instead of a hold count.
  - A case where the guard wrongly passes: `armed` exists on disk but is not a complete pair. The guard checks the directory only, so the later hold-count assertion would still fail. That is no worse than before the guard.
  - A case where the guard breaks a valid order: the subtests are sequential and have no `t.Parallel`, so no reordering makes it fire inside a full run.
- **F2 (grouping-project comment).**
  - The new wording says other create tests in this package make and assert a prime-forked pair. The review cites `lifecycle_integration_test.go:543`, which asserts `origin.ParentWorktree` is the prime, as evidence the premise holds package-wide.
  - The two-line split is at a clause boundary and `lint-comments` passes.
- **F3 (`FourRowRun` doc comment).**
  - The comment no longer cites another step, and its claim is the one the review verified.
  - The fixer changed the text from the review's proposal to two sentences ("No row after Seed-Child reads the recipe." then "One run of the whole list therefore covers those rows for every recipe a child may run."). The meaning is the same and `lint-comments` rejected the proposed clause-split line, so this is a lint-driven rewording and not a defect.

Throwaway repositories: none created.

Tool calls beyond context: none.
