```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.

- **G1:** `farmPrograms` judges carried programs from the toolchains the farm run actually got, not from the languages whose dependencies `farmDependencies` read.
- **G2:** this closes the first case. A hub with a readable `package-lock.json` whose listener provisioned no node no longer fails a pass on a node skip.
- **G3:** this closes the second case. A hub with no lock catches a provisioned toolchain that went missing on the farm.
- **G4:** this is the permitted enabler. The lease grant or the farmwire run result may carry the list back to `internal/gatecli`.

**Changes, each with what it traces to:**

- **C1:** `farmwire.RunResult.ExtraToolchains` (`internal/farmwire/runmessages.go:198-200`), the bump to `ProtocolVersion = 13` (`messages.go`), the `doc.go` sentence and the `pairing_test.go` tag row. Traces to G4, the run-result route. The protocol bump, doc line and tag row are forced by the new wire field, which `doc.go:84` covers: "A change to their shape bumps ProtocolVersion."
- **C2:** `internal/farmserve/runner.go:232` fills `result.ExtraToolchains`. Traces to G4 and G1.
- **C3:** `tierResult.farmExtraToolchains` (`internal/gatecli/tierrun.go:74-75`) and its copy in `runFarmAttempt` (`farmattempt.go:755`). Traces to G4 and G1, carrying the list back to gatecli.
- **C4:** `farmPrograms` now takes `[]farmwire.Toolchain`, and `runFarm` passes `result.farmExtraToolchains` to it (`farmroute.go:413, 547`). Traces to G1, and through it to G2 and G3.
- **C5:** `farmDependencies` no longer returns a language list, `placement` drops its `toolchains` field, and `runFarm` drops that parameter (`farmchoice.go`, `farmroute.go:126, 149`). Forced by C4, since the old signal would otherwise be left dead.
- **C6:** the failing line now says "had … on PATH", and its way forward points at "a toolchain distribution the farm holds incomplete" (`farmroute.go:585-589`). Forced by C4: the old way forward named a toolchain the listener could not read, which can no longer count as carried.
- **C7:** `TestFailOnCarriedToolSkips` is rewritten and `TestFarmDependencies` has its call-site edit (`farmroute_test.go`, `farmchoice_test.go:378`). Forced by C4 and C5.
- **C8:** `docs/gate-farm.md:309-312` and `internal/gatecli/farmdoc.go:229-231` describe the new rule. Forced by C4.
- **C9:** commit `1bc87a17`, which restores the space after "had" in the test expectations. Forced by C6 and C7.

**Goal points, each with the changes that build it:**

- G1: C2, C3 and C4.
- G2: C4. A language the listener did not provision is missing from the result's `ExtraToolchains`, so its programs are not counted and the skip stands. The test row "a pass whose test skipped for a program of a configured toolchain the run did not get stands" shows this.
- G3: C2, C3 and C4. A toolchain the run got counts whatever lock the worktree holds. Whether the skip path can be reached at all once `findToolchain` refuses a missing binary is a correctness question for the code-correctness lens, not a scope gap.
- G4: C1, C2 and C3.

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point has changes that build it.

Tool calls: none. I made no tool calls and created no throwaway repository.
