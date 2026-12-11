# Card 5 — Webstercli exports the run deps of a worktree

**Create:**
- `plan:internal/webstercli#RunAndSync` -> `func RunAndSync(location *lymcwd.Location) (websterengine.RunResult, error)`

**Uses:**
- `internal/webstercli#websterCLI.wire`
- `internal/webstercli#websterCLI.runDeps`
- `internal/webstercli#websterCLI.resolvePersistentPreRun`
- `internal/webstercli#fabricSync`
- `internal/webstercli#fabricSyncWayForward`

**Extends:**
- `internal/webstercli/doc.go`

**Intent:**
D5's `webster` kind: the host runner (card 8) runs the target worktree's webster run as `lym webster run` does in a fresh process, the fabric commit of its records included.

`RunAndSync` builds a fresh `websterCLI` and wires it for location through `wire` with the mode, directory and empty flag values `resolvePersistentPreRun` passes for `run` with no flags.
It then does what `run`'s RunE does after the standalone reed bring-up: `websterengine.Run(runDeps(), RunOptions{})`, then `fabricSync` with the label `run <outcome>` (`run ERROR` when the run failed), so the run's records are committed.
A run refused as busy skips the sync, as `run` does.
It answers the run's result and an error: the run's own error, or the sync's, each carrying `fabricSyncWayForward`; when both fail, the run's error names the sync failure additionally.
A wiring error is returned as is, so the runner records it as the run's failure.
It moves no logic out of `run`, whose RunE keeps mapping the same calls onto its envelope.
It adds no behaviour a test could tell from `lym webster run`'s, so it takes no test of its own; the runner's test (card 8) reaches the wiring path.

`doc.go` names the export and its one production caller, the host runner.

**ImpactSummary:** one new exported function in webstercli, whose only caller is the host runner (card 8); `run`'s path and every existing verb are unchanged.
