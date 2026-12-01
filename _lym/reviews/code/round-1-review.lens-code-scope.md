```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's changes to the amended board entry's goal points and the record's `Added after Discussion` entries.

**Decisions** (the decision record alone is the answer key, so these are the goal points under `## Goal`, plus the added entries):
- **G1:** one GOCACHE in the RAM root, shared by every run.
- **G2:** the 8192 MB bound over the cache, the prebuilt binaries and the logs.
- **G3:** a grant over the bound, or under the free-space floor, holds new grants until active runs end. It then trims least recently used files, never a binary in use, to three quarters of the bound.
- **G4:** the hold appears in the farm's queue report.
- **G5:** the caller sends the `cache/download` entries of go.sum modules the farm lacks.
- **G6:** the caller first runs `go mod download` for those its own cache lacks.
- **G7:** the tier runs locally when a module still cannot be sent.
- **G8 (from D10):** the trim comes before the free-space answer; the server answers busy while still short.
- **Exports:** the trim and the module request in the farm protocol.
- **A1:** Added entry "Septim recordings for D9, D11 and the stand-ins".
- **A2:** Added entry "Septim runs Ubuntu 26.04".

**Per change**
- **C1:** `farmwire/module.go` (`Module`, `CacheFile`, `IsModuleFile`, `ModuleDownloadDir`); the `Modules`, `MissingModules` and `ModuleBytes` fields in `runmessages.go`; `ProtocolVersion` 3→4; the `farmwire/doc.go` paragraph. Traces to G5 and Exports.
- **C2:** `farmserve/trim.go`; `ramroot.go` (`boundMB`, `noRoot`); `serve.go` (`CacheBoundMB`, `DefaultCacheBoundMB` default, gauge); the `scheduler.go` hold, trim and `weigh`. Traces to G2, G3 and G8.
- **C3:** `scheduler.go` `report()` carrying `Hold`. Traces to G4.
- **C4:** `gatecli/farm.go` adding `hold` to `gate status`, plus its `gatecli/doc.go` line. Traces to none; see finding 1.
- **C5:** `farmserve/modules.go` (`missingModules`, `receiveModules`); `connection.go` `answerLease` and `startRun`'s `modules`; `runsession.go` `layOutTree`. Traces to G5 on the server side.
- **C6:** `runner.go` `moduleDownloadDirName` moved to `farmwire.ModuleDownloadDir`. Forced by C1; the GOPROXY setting is unchanged.
- **C7:** `farmlisten/modules.go` (`WorktreeModules`, `ModuleSource.Archive`, `ModuleArchive`) and its doc lines. Traces to G5 and G6.
- **C8:** `gatecli/farmchoice.go` (`farmModules`, the frame-cap stay-local, `startWait`'s `Modules`). Traces to G5; the frame-cap fallback is forced because the request travels as one frame.
- **C9:** `gatecli/farmattempt.go` (`farmTree.Modules`, the fallback "the farm lacks modules this machine cannot send it", `ModuleBytes`, the module stream ahead of the tree) and `farmroute.go` `worktreeTree` fields. Traces to G6 and G7; the `farmroute.go` change is forced.
- **C10:** the `cmd/lymfarm` `-test-bound` flag. Forced by the tier1 trim test that the D13 acceptance criteria ask for.
- **C11:** `farmserve/doc.go` rewrite, which drops "the Go caches … only grow". Forced by C2 and C5.
- **C12:** tests:
  - the protocol 3→4 pins in `relay_test.go`, `socket_test.go`, `state_test.go` and `pairing_test.go`, and the `reflect.DeepEqual` switches in `scheduler_test.go` and `farmroute_integration_linux_test.go`, which the new slice fields force;
  - `fakeRoot` in `runsession_integration_linux_test.go`, forced by C2's signature change;
  - `TestChooseTrim`, the new `TestScheduler` rows, the two `ramroot_integration` tests, `TestModuleCacheFile`, `TestIsModuleFile` and `TestFarmRunGetsTheModulesItLacks`, which trace to G3, G5–G8 and the acceptance criteria.

**Per decision**
- **G1:** no change in this diff. It is already built: `runSettings` sets GOCACHE to the RAM root (`internal/farmserve/runner.go:205`), and `-mod=readonly` comes from `runGoFlags` (`runner.go:35`). The diff counts that GOCACHE in the bound. Not a gap.
- **G2:** C2.
- **G3:** C2, plus C10 and C12 for its tests.
- **G4:** C3.
- **G5:** C1, C5, C7, C8.
- **G6:** C7, C9.
- **G7:** C9.
- **G8:** C2.
- **Exports:** C1.
- **A1:** no change. It records the Septim probe and seccomp recordings for the D9/D11 stand-ins; this part's goal takes none of them, so it asks nothing of this diff.
- **A2:** no change. It sets Septim's distribution for the farm's setup and apt answers; this part touches neither.

**Findings**
1. **NIT · scope** · `internal/gatecli/farm.go:343`
   - **Summary:** `gate status` now prints the farm's `hold`, and the `gatecli/doc.go:434` line documents it. The goal asks only that the hold be carried in the farm's queue report, which `scheduler.go:287` already does; the chooser already reads it at `internal/gateslot/chooser.go:181`. No goal point licenses showing it in `gate status`.
   - **Evidence:** diff 006, `internal/gatecli/farm.go` hunk at lines 340–346; record line 5 ("the hold in the farm's queue report").
   - **Fix:** keep the change and have the parent rule it in scope, or drop it with its doc line.

No other change lacks a trace, and every goal point is built by a change or already present before this diff.

Tool calls: none. Throwaway repositories created: none.
