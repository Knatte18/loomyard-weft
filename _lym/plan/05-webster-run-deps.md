# Card 5 — Webstercli exports the run deps of a worktree

**Create:**
- `plan:internal/webstercli#RunDeps` -> `func RunDeps(location *lymcwd.Location) (websterengine.RunDeps, error)`

**Uses:**
- `internal/webstercli#websterCLI.wire`
- `internal/webstercli#websterCLI.runDeps`
- `internal/webstercli#websterCLI.resolvePersistentPreRun`

**Extends:**
- `internal/webstercli/doc.go`

**Intent:**
D5's `webster` kind: the host runner (card 8) runs `websterengine.Run` for the target worktree under the same deps `lym webster run` builds.

`RunDeps` builds a fresh `websterCLI`, wires it for location through `wire` with the mode, directory and empty flag values `resolvePersistentPreRun` passes for `run` with no flags, and answers `runDeps()`.
A wiring error is returned as is, so the runner records it as the run's failure.
It moves no logic: `run`'s own path keeps calling `runDeps` on its wired CLI.
It adds no behaviour a test could tell from `lym webster run`'s, so it takes no test of its own; the runner's test (card 8) reaches it.

`doc.go` names the export and its one production caller, the host runner.

**ImpactSummary:** one new exported function in webstercli, whose only caller is the host runner (card 8); `run`'s path and every existing verb are unchanged.
