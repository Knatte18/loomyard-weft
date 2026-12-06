verdict: fixed

## Parent changes

- `docs/overview.md`: the parent added the `internal/loomcore` tree line and the area's derived host grants; the task added the `autonomy-route` row to the autonomy table in another section, and the merge holds both, so no decision is touched.
- `internal/lymdirs/dirs.go`: the parent extended `FarmPrebuiltDirName`'s doc comment; the task's `AutonomyDirName` sits elsewhere in the file and the merge holds both, consistent with D3 and D4's `.lym` placement.
- `internal/loomcli` (`7a25dac71` and the test splits): verb decisions move into `internal/loomcore` and `decisionReceivers` is dropped; no orch notice path is added or changed, and the task's one-line `wiring.go` change for D3's run tag still compiles and passes.
- `internal/reedcli` (`watchdog.go`, `cli.go` and the test rewrites): a test seam for the durable log sink; it leaves `oomnotice.go`'s run tag from D3 untouched.
- `internal/sheddriver/tackler.go` (`1c79bd680`): the tackler's strand stops once its verdict is read; its hand-on still goes through the same orch notice path, which D3 reroutes, so the change agrees with the record.
- `contracts/stencils/darn` and `contracts/stencils/loom`: measurement-planning and code-review rubric text; outside D1 to D4 and the record's `contracts/stencils/autonomy` scope.
- The rest (`internal/gatecli`, `internal/gaterun`, `internal/farmserve`, `internal/areacli`, `internal/areaengine`, `internal/hubreconcile`, `internal/landingshed`, `internal/runpusher`, `internal/reedengine`, `internal/boardcli`, `internal/boardengine`, `internal/pairteardown`, `internal/shortcutcli`, `internal/shuttleengine`, `cmd/lym`, `cmd/lymfarm`, docs and research): outside every package the record's scope names, and none adds a run's post to an orch; no conflict.
- Check: `go build` and `go vet` of the scope packages pass, and `lym gate test` on them passes at tier0 (5486 passed, 0 failed) and tier1 (6295 passed, 0 failed).

## Fixes
