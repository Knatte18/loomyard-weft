```yaml
lens: code-correctness
outcome: reported
```

Task: correctness of the code the diff changes. Lens: code-correctness.

**Functions and branches, with the case I ran and the verdict:**

- **`TestDescribeEntry_CleanGateAsksToUndoAStrayEdit`, setup.** `newDescribeTestEnv` gives `WorktreeRoot` as its own absolute subdirectory, `<tmp>/worktree` (`internal/shedrecipe/fixture_test.go:275`). `git init` runs there, `a.txt` is committed, then overwritten. `DescriptionPath` sits in a separate `t.TempDir()` (`entries_describe_test.go:27-28`), so the producer's output never shows up as a dirty path. **Correct.**
- **`describeEntry` with `gatesCfg("clean", 3)`.** `resolveGateSpec` → `resolvePlainGateClosure` "clean": `requireAbsRoot` passes on the absolute `WorktreeRoot` and returns `NewCleanGate` (`entries_gate.go:197-198`). The clone-and-swap loop replaces `gate[0].Gate` with `NewUndoCleanGate`, keeping `Name`="clean" and `Attempts`=3 (`entries_describe.go:39-44`). **Correct.**
- **`describeEntry` construction error path.** With every seam filled, the seam checks pass and `err` is nil. A non-nil error fails the test at once through `t.Fatalf`, so no later step runs on a nil producer. **Correct.**
- **Producer run.** `shedfake.SeatRunner.Run` appends the table it receives to `GotTables` (`shedfake.go:388`). That table comes from the `tables` closure, which puts the swapped `gate` ahead of the `DescribeTable` table's own gate, which is empty here (`entries_describe.go:59-66`). So `GotTables[0].Gate` is `[{clean, 3, undo gate}]`. `leadDoneResult` carries a passing `GateOutcome`, so the fake never evaluates the gate and the outcome is Done. **Correct.**
- **The `len(fake.GotTables) != 1` and gate-shape checks.** Both use `t.Fatalf` before indexing, so a zero-length table or gate cannot panic. **Correct.**
- **`gate[0].Gate()` on the dirty tree.** `NewUndoCleanGate` → `NewCleanGate` finds `a.txt` dirty and fails. `DirtyPaths` runs again and the findings are `"...: a.txt.\nNever commit: put each changed file back as the task branch holds it, ..."` (`cleangate.go:49`). All three `want` strings are present and "Commit each one" is absent. **Correct.**
- **Mutation: the swap removed.** The gate would be `NewCleanGate`, whose findings come from `verifytree.UncommittedFindings`: "Commit each one that belongs to the change..." (`verify.go:356`). The test would fail on the missing "Never commit" and "put each changed file back" and on the present "Commit each one". So the test catches a regression in the swap. **Correct.**
- **Error from the gate call.** A git failure returns a non-nil error and the test fails through `t.Fatalf`; nothing is swallowed. **Correct.**

**Findings:** none.

**Tool calls:**
1. `internal/shedrecipe/fixture_test.go:270-320` and `env.go` `gateFindingsPath`: my context lacked whether `newTestEnv`'s `WorktreeRoot` is its own absolute directory, separate from the files the producer writes.

I created no throwaway repositories.
