```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the decision that asks for it.

**Decisions**
- G1 (Goal, Idea): find why the runner cannot execute the sent .NET distribution, and fix it. Built by C1, C2 and C3.
- G2 (Goal, Idea): "with a tier2 test that runs a .NET tier through a farm server". Built by no change.
- G3 (Goal, Measure once it runs): timed farm and local runs, and figures added to `docs/research/farm-dotnet-live-trial.md`. A1 drops it, and the diff leaves that doc and all timing alone, which is what A1 asks.
- A1 (Added after Discussion: Farm .NET timing moves to a follow-up note): this is a drop, so no change is needed. The diff conforms.
- A2 (Added after Discussion: A kept toolchain with closed modes is repaired): built by C2 and C5. Its rationale is that a farm already holding a 0700 copy runs dotnet with no resend. C3 is what meets that rationale, because the hub never sends a version the farm already holds.

**Changes**
- C1: `openToEveryUser`, applied to a new distribution in `storeToolchain` (`internal/farmserve/provision.go:550` and `:573-588`). Traces to G1.
- C2: the already-kept branch of `storeToolchain` returns `openToEveryUser(target)` (`provision.go:556-557`). Traces to A2.
- C3: `prepareInstallDirs` opens each kept distribution at every root-mode start (`internal/farmserve/serve.go:447-452`, with its doc at `:430-431`). Traces to A2's rationale and to G1. Without it, a farm that already kept a closed copy stays broken, since no send reaches C2's branch for that version. The commit 15d7b28ff message states this reason.
- C4: the `doc.go` lines on toolchain modes (`internal/farmserve/doc.go:162-163`). Forced by C1 and C2, since the package doc describes how a distribution is kept.
- C5: `internal/farmserve/toolchainmode_linux_test.go`. Traces to A2's "with a test" (its row `AVersionKeptWithClosedModes`) and to G1 (its row `ANewVersion`).
- C6: the kept 0700 copy added to `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` (`internal/farmserve/rootprep_linux_test.go:84-96`). Forced by C3.

No change traces to nothing, and no commit in the range carries a `Pattern-Departure:` trailer.

**Findings**

1. **MEDIUM, class scope.** Location: G2, the board entry's requested tier2 test. The diff adds no tier2 test that runs a .NET tier through a farm server, and no `Added after Discussion` entry drops that request.
   - Evidence: the decision record's Goal Idea at `_lym/discussion/decision-record.md:12-13` asks for the fix "with a tier2 test that runs a .NET tier through a farm server".
   - The diff's only new tests are the tier0 `toolchainmode_linux_test.go` and the tier1 `rootprep_linux_test.go` addition (diff lines 74-218).
   - `_lym/landing/summary.md`, under "Design decisions", states "No new end-to-end test runs .NET through a farm server." It points instead to the existing tier1 test at `internal/gatecli/farmdotnet_integration_linux_test.go:154-155`.
   - The record's two added entries (`decision-record.md:26-36`) cover timing and kept copies only.
   - The writer's reason may be sound: the test farm runs commands as the server's own uid, so a farm test cannot show the fault. Even so, leaving out a requested goal point is the parent's ruling to make, not the writer's.
   - Fix: add the tier2 farm test, or defer to the run's parent to rule that it is dropped.

Tool calls: none. My context already held the decision record, the board entry, the diff, the commit messages and the summary.

Throwaway repositories created: none.
