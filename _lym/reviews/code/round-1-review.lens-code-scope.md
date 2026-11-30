```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points.

**Goal points** (decision record alone; the record has no `Added after Discussion` entries)

- **G1** — Each tier and build shell starts in its own `systemd-run --user --scope` with a low `CPUWeight`.
  - Built by C1 (the capped tier scope), C2 and C4.
- **G2** — That scope gets the same `MemoryMax` as the pane scope it leaves, so the memory cap still holds.
  - Built by C2: `ownMemoryMax`, with the carried value passed as a limit above 0, so `MemorySwapMax=0` mirrors the pane scope's `startScopeArgs`.
- **G3** — The nice value stays as the fallback where no scope starter is found.
  - Built by C3 and C4: `lowerGroupPriority` is still called inside `start`.
- **G4** — Agent sessions and lym daemons keep normal weight.
  - Built by leaving `reedengine`/`capProcessMemoryPlatform` untouched, and by only `gatecli`'s tier and build shells going through `RunScopedVia`.
  - The one wider reach is C1b, below.
- **G5** — Check by hand under gate load that typing no longer lags.
  - This is a manual check that no diff can carry. `_lym/landing/summary.md` lists it under "To check by hand". No finding.

**Changes and their trace**

- **C1** — `scopeArgs` puts `CPUWeight=1` on every scope `proc` starts (`internal/proc/memorycap_linux.go:128-134`).
  - a. Capped tier scope: G1.
  - b. `proc.RunMemoryCapped`'s scopes: none (finding F1).
  - c. The probe scope: forced by C1, since the probe shares `scopeArgs`.
  - d. `OOMPolicy=continue` on a scope with no cap: forced by C2's uncapped scope.
- **C2** — `RunScopedVia` replaces `RunMemoryCappedVia`, with the limit-0 path: `runScopedPlatform`, `ownMemoryMax`, `wantMax` as a string, `noMemoryMax`. Traces to G1 and G2.
- **C3** — Fallback in place: no starter, or `cmd.Env` naming no user bus (`namesUserBus`, `userBusEnvPrefixes`). Traces to G3.
  - The user-bus condition goes slightly past "where no scope starter is found", but it is the case where `systemd-run` cannot reach a starter. I judge it inside G3's licence, so no finding.
- **C4** — `runTiedChild` runs every shell through `RunScopedVia`; `capKilled` is limited to `memoryLimit > 0` (`internal/gatecli/child.go:92-93`). Traces to G1.
- **C5** — `scopeStartRefusal` in `runBuild` and `runInvocations` (`build.go:54-56`, `tierrun.go:411-417`, `675-678`): forced by C2, which adds the new failure mode of an uncapped scope that does not start.
- **C6** — Windows `runScopedPlatform` and the `startAndWait` helper: forced by C2's cross-platform entry point.
- **C7** — Docs and comments are forced by C1, C2 and C4:
  - `gatecli/doc.go`
  - `proc/doc.go`
  - the file headers of `child.go` and `memorycap_linux.go`
  - the `spawnobservability_test.go` allowlist reason
  - the line breaks of commit bf5e11443
- **C8** — Tests are forced by C2 and C4:
  - `TestRunScopedVia_TheScopeHoldsALowCPUWeightAndItsMemoryLimit`
  - `TestUncappedTierAndBuildShellsRunInALowCPUWeightScopeThatKeepsTheSessionsCap`
  - the `RunMemoryCappedVia`→`RunScopedVia` test renames

Every goal point is built by some change; the entry has no unbuilt goal point.

**Findings**

- **F1** — severity LOW, class `scope`.
  - Location: `internal/proc/memorycap_linux.go:129`, `scopeArgs`.
  - Summary: `CPUWeight=1` also lands on every `proc.RunMemoryCapped` scope. Its only production caller is `internal/testcover/runner.go:231`, which `cmd/testtiming/redundancy.go` imports. That is a separate dev-tool binary's test-binary runs, not a gate tier or build shell. The entry asks for low weight only on "each tier and build shell", and no `Pattern-Departure:` trailer licenses the extension. The commit message (796dc2352) and `_lym/landing/summary.md` ("That covers … the test binaries `proc.RunMemoryCapped` runs") state the extension but give no licence for it.
  - Evidence: `internal/testcover/runner.go:231`; the grep result "cmd/testtiming/redundancy.go" as the sole non-test importer of `internal/testcover`; the decision record at `_lym/discussion/decision-record.md:13-15`.
  - Fix: either make the weight a `scopeArgs` input that only the `RunScopedVia` path sets, or have the parent rule that the extension is in scope.

**Tool calls**

1. A grep for `internal/testcover` importers and `MemoryLimit` use. My context showed only `cmd/testtiming/redundancy.go` from an earlier mixed grep; I needed to confirm no lym binary path reaches `RunMemoryCapped` through `testcover`.
