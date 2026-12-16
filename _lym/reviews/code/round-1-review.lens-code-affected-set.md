```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens on the one-test diff in `internal/dobbyengine/loop_test.go`, with the rubric's rule, PATTERN, stencil and commit-message checks.

**What each change reaches, and whether it's covered**

1. **New test `TestRun_FreshStartRespawnsTheChildOfACutRun`** (`loop_test.go:1007-1063`)
   - It calls `newLoopHarness`, `h.run`, `h.noticed`, `RunView`, `actVerdict`, `producerRunShed` and `runStateRunning`. Their signatures are unchanged, so they're covered.
   - It calls `battenshed.NewInnerRun`, `battenshed.InnerRunDeps`, `battenshed.SpawnConfirmedFile` and `battenshed.ChildDriverDead`. The exported signatures match what's at `innerrun.go:249`, `deps.go:161`, `innerrun_spawnconfirm.go:23` and `deps.go:351`. Covered.
   - The hand-written marker `"1\n"` matches the format `recordSpawnConfirmed` writes (pid plus newline) and that `spawnConfirmed` reads (`innerrun_spawnconfirm.go:31-38`). The format is covered, but see Finding 1 for the stand-in rule.
   - Repo rules: `PATTERN-test-speed` (`tiergate.Require(t, 0)` first, `t.Parallel`, no spawn, nothing waits out a real duration) is covered. `PATTERN-test-isolation` (`t.TempDir`) is covered. `PATTERN-test-stand-ins` is **not** met; see Finding 1.
2. **File header line added** (`loop_test.go:3`): it states what the new test pins. Covered.
3. **New test imports `internal/battenshed` and `internal/shedengine`**
   - Import cycle: no file in battenshed or shedengine imports dobbyengine. Covered.
   - The `TestToldGeometryInvariant_AllowlistOnly` allowlist (`seam_enforcement_test.go:20-52`) governs production imports. This is a test file, and the verify gate decides it. Covered.
4. **Docs, stencils, fixtures**: no production symbol, output, key or message changed, so no doc, stencil, fixture or `doc.go` needs an update. Covered.
5. **Declared PATTERN changes**: the directive declares none. Nothing to land.
6. **Commit message (`792dab23`)**: it carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The amended record says no bug was fixed, so no Root-Cause trailer is required. There is also no departure trailer to excuse Finding 1. Its claims ("one full pass", "spawns the child's driver again", "no notice", "no production code changes") match the diff. Covered.

**Findings**

- **Finding 1**
  - Severity: BLOCKING
  - Class: design
  - Location: `internal/dobbyengine/loop_test.go:1021-1052`
  - Summary: The new test adds stand-ins for other repository modules, which `PATTERN-test-stand-ins` forbids ("No change adds a stand-in this rule forbids"). The diff carries no `Pattern-Departure:` trailer.
    - It hand-writes battenshed's spawn-confirmation record (`loop_test.go:1023-1026`). The pattern says a record of another module is written only by that module's own writer, and that writer is `recordSpawnConfirmed` (`innerrun_spawnconfirm.go:61`).
    - It fills seams that other modules fill in production, so each fake simulates that module:
      - `ReadStatus` returns a hand-built `shedengine.Status`; production is `state.ReadJSON[shedengine.Status]` in `battencli/wire.go:1492-1494`.
      - `DriverStrand` and `DriverAlive`; production is `battencli/wire.go:1317-1330`, reading reed's directory rows.
      - `Spawn`; production is battencli's loom-session spawn, `wire.go:1485-1491`.
      - `SpawnPass` replaced by a direct in-process `row.Call`; production is beamcli's spawn of `lym batten run`, `beamcli/dobbydeps.go:524`.
    - Per the pattern, a test that cannot drive the real module belongs in that module. The row half is already pinned there by `battenshed/innerrun_test.go:594` (row `RunningConfirmedByAnEarlierPidSpawns`) and `:653` (row `DeadStrandWithAFreeLockSpawns`).
  - Evidence: `pattern/PATTERN-test-stand-ins.md` ("A repository module has no stand-in", "Standing fakes"); `battencli/wire.go:1317-1330` and `:1485-1494`; `beamcli/dobbydeps.go:524`; `loop_test.go:1023-1052`.

No throwaway repositories created.

Tool calls:
1. Read `internal/dobbyengine/seam_enforcement_test.go` and grepped for reverse imports and battenshed/shedengine use in dobbyengine, to check the new imports against the package's import allowlist and for an import cycle. My context didn't hold either.
