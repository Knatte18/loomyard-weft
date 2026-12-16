```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I trace each change in the diff to a goal point of the board entry and report each decision the diff leaves unbuilt.

**Decisions.** The answer key is the decision record alone. The goal points are the entry's Delivers D1–D7 and its Exports. The Goal says it "Takes: the Sketch's decision record whole", so each Dn is read in full. The record holds no `Added after Discussion` entries and no `## Rulings`.

**Per change, and the decision it traces to:**
1. `internal/configengine/layers.go`: `coveringCategory` exported as `CoveringCategory`, with its three call sites updated. Traces to D4 and Exports.
2. `internal/sandboxhub/table.go`: the rows, flag kinds, `Rows`, `FlagKindOf` and `HelpText`. Traces to D3, and to D1 for the help.
3. `internal/sandboxhub/judge.go`:
   - `Request`, `Facts`, `Admission`, `Judge`, `Admit`, the caller, shape, flag, slug and config-read checks, and `childArgs`: trace to D2 and D3.
   - `judgeTenting`: traces to D5.
   - `readFacts`, `primeOf`, `taskWorktrees` and `tentingState`: trace to D2, D3 and D5.
4. `internal/sandboxhub/configrules.go`: traces to D4, and to D5 through `isTentingOnRequest`.
5. `internal/sandboxhub/records.go`: traces to D6.
6. `internal/sandboxhub/runner.go`: traces to D7.
7. `internal/sandboxhub/doc.go`, with the package doc moved out of `sandboxhub.go`: forced by changes 2–6.
8. `internal/sandboxhub/judge_test.go` and `export_test.go`: trace to the acceptance-criteria test for D1–D7.
9. `internal/shuttleengine/codexengine/config.go` (the `homeKey` and `operatorHomeKey` constants and `LaunchPreparedKeys`) and `internal/shuttleengines/shuttleengines.go` (the `ConfigModule.LaunchPreparedKeys` field). Forced by D4's `codex.home` and `codex.operator_home` rule: `PATTERN-shuttle-provider-seam` bars `sandboxhub` from importing the concrete engine. Commit `06df121` states this, so it is not unrequested scope.
10. `internal/sandboxcli/{cli.go,doc.go,cli_test.go,testmain_test.go}`: traces to D1. The refusal inside a tent is the interim for the broker half, which the Goal leaves to sandbox-verb-broker.
11. `cmd/lym/main.go`, wiring and the module list: traces to D1.
12. `cmd/lym/sandbox_coverage_test.go`, the excluded-module entry: forced by change 11.
13. `docs/overview.md`, the module tree: forced by changes 2–6 and 10.
14. `pattern/PATTERN-cli-cobra.md`, the `sandboxcli` deviation line: forced by change 10.
15. `internal/loomcli/drivewiring.go` (`driveEnviron`), its test and the `doc.go` lines: trace to D7.
16. Commit `3399e35`, which limits a config write to the default layer alone: traces to D3, whose config write row admits `--layer default`.
17. The board read rows admit `--body` and `--record` on `board get`, `--label`, `--project`, `--sort` and `--text` on `board list`, and `--label` and `--text` on `board find`. These trace to no decision (finding F2).

**Per decision, and the changes that build it:**
- **D1:** changes 10, 11 and the help in 2. Built for the untented side; the tented side is left to sandbox-verb-broker per the Goal.
- **D2:** changes 3 and 8, partly. The check that the hub at the recorded path carries the target's shortname is missing (finding F3).
- **D3:** changes 2, 3, 8 and 16, partly. The `internal/driftcli` change is missing (finding F1).
- **D4:** changes 1, 4 and 9.
- **D5:** change 3 (`judgeTenting`) and change 4 (`isTentingOnRequest`).
- **D6:** change 5, with the path judged in change 3.
- **D7:** changes 6 and 15. The daemon's wait and stop and the keep-warm text are left to sandbox-verb-broker per the Goal.
- **Exports:** the judge, `Request`, `ChildEnv`, `Run`, `HelpText`, `CoveringCategory` and `sandboxcli.Command` are exported. The argv builder and the records reader are reached through `Judge` and `Run`; this is no finding.

**Findings**

- **F1 — BLOCKING — scope — `internal/driftcli/amend.go` (`callerBy` and `checkParentCaller`) and `internal/driftcli/doc.go`.**
  The D3 change to the `drift defer` caller check did not land, yet the `drift defer` row is in the table and is admitted.
  - D3 asks `drift defer`'s caller check to admit a caller that `sandboxhub.RunMayWrite` permits. It names the change to `callerBy` and `checkParentCaller` and to the "Amend and defer" section of `driftcli/doc.go` (`_lym/discussion/decision-record.md:92-95`).
  - The Goal takes that record whole. Its list of what it leaves to sandbox-verb-broker names only the broker request, the daemon's wait and stop, and the keep-warm text (`decision-record.md:5-6`).
  - The diff stat lists no `internal/driftcli` file, and `summary.md` ("Out of this change") moves the permit to the broker part without any record entry allowing it.
  - Effect: the row `drift defer` (`internal/sandboxhub/table.go`, diff 007 line 735) is admitted, but the child's `callerBy("defer")` (`internal/driftcli/cli.go:377`) runs `checkParentCaller`. That check admits only the parent or the operator's shell (`amend.go:132-151`), so every admitted `drift defer` from a sandbox caller fails in the child.
  - Fix: land the D3 change to `callerBy`, `checkParentCaller` and `driftcli/doc.go`. If the change cannot land in this part, drop the `drift defer` row and have the parent record the deferral.

- **F2 — LOW — scope — `internal/sandboxhub/table.go` (diff 007 lines 707-711), the board read rows.**
  The rows admit flags that D3 does not list.
  - D3 lists the board reads with no flags (`decision-record.md:72`). It names flags only for config, promote, tender and loom resume, and every flag a row does not declare is refused (`decision-record.md:64`).
  - The diff admits `--body` and `--record` on `board get`, `--label`, `--project`, `--sort` and `--text` on `board list`, and `--label` and `--text` on `board find`. The only grounds given are a "Design decisions" bullet in `summary.md`.
  - None of these flags names a file (`internal/boardcli/cli.go:397-398, 1046-1047, 1119-1122`), so the risk is low. The widening is still unlicensed.
  - Fix: drop the extra flags, or ask the parent to record them.

- **F3 — MEDIUM — scope — `internal/sandboxhub/judge.go` `readFacts` (diff 006 lines 617-639).**
  D2 requires that the target hub be recorded on this machine at the path its Bolt shortname names, as `RunMayWrite` checks (`decision-record.md:47`).
  - `readFacts` looks up only `recordedHub(target)`. It never reads `fabricengine.ReadShortname` at that path to compare, which `RunMayWrite` does (`internal/sandboxhub/sandboxhub.go`, the `RunMayWrite` body).
  - Write rows partly recover this through the child verbs' own `RunMayWrite` guards. The read rows, `records` and `loom resume` have no such guard.
  - Fix: in `readFacts`, read the Bolt shortname at `facts.HubPath` and refuse unless it equals the target, naming the mismatch.

I made no tool calls and created no throwaway repositories.
