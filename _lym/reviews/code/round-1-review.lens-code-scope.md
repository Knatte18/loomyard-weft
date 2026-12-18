```yaml
lens: code-scope
outcome: reported
```

code-scope lens: trace each change in the diff to the goal points of the board entry, and each goal point to the changes that build it.

**Decisions.** The record has no `## Decisions` section, no `Added after Discussion` entries and no `## Rulings`. The goal points of `## Goal` are:
- **G1.** Cut the import closure every test package pulls in through `tmuxkit`.
- **G2.** A package whose tests use no tmux imports no tmux kit.
- **G3.** What every test binary needs from its `TestMain` comes from a leaf kit that imports as few lym packages as it can.
- **G4.** After the change, a change to `internal/lymdirs` alone reaches only the packages that import it through code they use.
- **B1.** No test is cut or replaced, and the tests that start tmux still start a real tmux server.
- **B2.** A package whose `TestMain` sets up shared state keeps it; only its imports move.
- **B3.** The change description names, for each of the 13 closure packages, how many tested packages a change reaches before and after.

**Changes and what each traces to**
- **C1. New `internal/testkit/testmain`.** `main.go` plus the files moved out of `tmuxkit` (gitentry, proc, pushers, reexecguard, stalesocket, tmuxallowed) and their tests. Traces to G1 and G3; the moved tests carry B1.
- **C2. `tmuxkit.go` cut down to its server starts on top of `testmain`.** Includes its integration test's `socketFile` and `testmain.Registered`. Traces to G1, G2 and B1.
- **C3. `internal/lock/oslock` split, with `lymtemp` moved onto `oslock`.** Traces to G3 and G4, since it takes `lock`, `fsx` and `lymdirs` out of the entry point's closure. The `docs/overview.md` and `PATTERN-lym-files.md` lines are forced by it.
- **C4. `fswatch` drops its logger debug line.** Traces to G3 and G4, since it takes `logger`, `lymdirs` and `lymcwd` out of the closure. Its doc and leaf test are forced.
- **C5. Every `TestMain` and `testmain_*_test.go` switches to `testmain.Main`.** Traces to G1 and G2. The import-only edits keep each package's setup, which satisfies B2.
- **C6. Test files that used probes, `KillPushersOnCleanup` or `BindStaleSocket` now call them on `testmain`.** This covers driftcli, gatecli, machinecli, shedverbs `loop_integration_test`, reedcli, loomcli, landingqueue, parentlock and others. Traces to G2.
- **C7. The `testmain:` finding prefix and the gateslot `runlog.go` constants and fixture.** Forced by C1.
- **C8. Guards follow the split.** This covers the tmuxisolation rename, `tmuxkitspawn`, emptying the tierpurity allowlist, the hermeticenv and spawnobservability entries, and `kitMayImport` in the testkit enforcement test. Forced by C1 and C2.
- **C9. New `TestEnforcement_TestmainClosureReachesNoDirectoryNames`.** Traces to G3: it holds the leaf closure shut.
- **C10. Doc and pattern renames from `tmuxkit.Main` to `testmain.Main`.** Covers `PATTERN.md`, `pattern/*`, `docs/*`, `gatecli/budgetdoc.go`, `gitkit/hermetic.go`, `hardenshed/live.go`, accountkit and costkit. Forced by C1.
- **C11. `PATTERN.md` rewordings of the test-speed, test-stand-ins and test-only-code entries.** These entries do not otherwise depend on the split. Commits 914e9c09a and 00e53116b give the reason: keep `PATTERN.md` under its headroom line and rule-text cap after the test-isolation entry grew. That makes them forced by C10.
- **C12. Research study preamble and README index outcome.** Forced by `PATTERN-research-preamble`, since the change acts on the study.
- **C13. `internal/shedverbs/loop.go`: `recordTerminatingSignals` waits up to `signalDeliveryBound` for a lym end's signal, plus a new `loop_test.go` row.** Commit 7e3756835. Traces to **none**.

**Goal points and the changes that build them**
- **G1:** C1, C2, C5.
- **G2:** C2, C5, C6. Partly unbuilt: `internal/shuttleengines` still imports `tmuxkit` although its tests start no tmux (see finding 2).
- **G3:** C1, C3, C4, C9.
- **G4:** C3 and C4. The resulting reach figure is the change description's claim; the other lenses own checking it.
- **B1:** C1 and C2 move every test intact (similarity 90–99%). The tmux-starting tests keep calling `Socket`, `KillOnCleanup` or `PackageServer`, which start real servers.
- **B2:** C5. The remaining changed `TestMain` lines are comments only.
- **B3:** the change description's "Reach before and after" table, which lists 13 rows.

**Findings**

1. **MEDIUM, scope.** Location: `internal/shedverbs/loop.go:555-580` and `internal/shedverbs/loop_test.go:1600-1660`.
   - The diff changes when a step loop writes its stop. `recordTerminatingSignals`'s `signalled` now waits up to 4s for the signal of a lym end that `EndedBy` reports.
   - No goal point or bound asks for this, and nothing in C1–C12 forces it.
   - Commit 7e3756835 carries no body, no trailer and no `Pattern-Departure:`.
   - The change description at `_lym/landing/summary.md` does not mention it.
   - Fix: move it to its own task, or get a parent ruling that keeps it here.

2. **LOW, scope.** Location: `internal/shuttleengines/shuttleengines_test.go:25` (import) and `:248` (`tmuxkit.ServerEnviron` call).
   - G2 says a package whose tests use no tmux imports no tmux kit.
   - The `shuttleengines` tests start no tmux server. They import `tmuxkit` only for the pure `ServerEnviron` filter, which is allowlisted in `cmd/lym/tierpurity_test.go` as spawn-free.
   - So that test binary still links `tmuxkit` and its `agentname` import.
   - The summary's claim that "Only test packages that start a tmux server import it" does not hold for this package.

No throwaway repositories created.

Tool calls:
1. `git diff` of `gitkit/hermetic.go`, `hardenshed/live.go`, `reedengine/config_test.go` and `parentlock/store_test.go`, plus `git log` of `shedverbs/loop.go`. My context had these files only in the diff stat, not their hunks or the commit that touched `loop.go`.
