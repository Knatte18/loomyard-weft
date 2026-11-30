```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions (from the board entry's `## Goal`; the record has no `Added after Discussion` entries)**
- **G1.** A hub-level key that caps runs in flight across the prime and every beam. Every dobby checks it before a start, beside its own `beam.max_runs`.
  - Built by C1, C2 and C3. C4 is a change C2 forces.
- **G2.** The README's Settings table shows the hub cap beside each beam's.
  - Built by C5, but the cap sits on the hub line under the table, not inside it (finding 1).

**Changes**
- **C1. The key** → G1.
  - `internal/dobbyengine/config.go`: `HubMaxRunsKey`, `Config.HubMaxRuns`, its category, the negative-value check.
  - `internal/dobbyengine/template.yaml` and `internal/dobbyengine/config_test.go`.
- **C2. The start-step check** → G1.
  - `internal/dobbyengine/starts.go`: `HubSlots`, the check in `startReady`, `hubCapHolds`.
  - `internal/dobbyengine/loop.go`: `Deps.HubSlots`, `daemon.hubCapHeld`.
  - `TestStartReady_HubMaxRuns` and the `internal/dobbyengine/doc.go` start bullets.
  - The front-task exemption from the hub cap traces to no decision (finding 2).
- **C3. The hub-wide count** → G1.
  - `battencli.HubSlots` and the `battenRunsWhere` refactor in `internal/battencli/dobbyreads.go`.
  - The wiring in `internal/beamcli/dobbydeps.go:468` and `hubslots_integration_test.go`.
- **C4. View and status lines** → forced by C2.
  - `BuildView` lists a waiting task's reasons as "the conditions the dobby's start step checks" (`internal/dobbyengine/view.go:110`). Without the change, `Ready()` and the reasons would be wrong.
  - Files: `View.HubMaxRuns`, `WaitingTask.AtHubMaxRuns`, `ViewInput.Hub`, the `view_test` row, `DobbyViewReader.Read`, `overviewdobby.go`, both `keynames.go`, the `beamcli/cli.go` help text, and the `dobbyengine/doc.go` view bullet.
- **C5. README Settings** → G2.
  - `internal/boardengine/beammodes.go`: `HubSettings.MaxRuns` and the hub line.
  - `internal/hubgeom/beammodes.go`: `readHubSettings`.
  - The `boardengine/doc.go`, `hubgeom/doc.go` and `docs/overview.md:503` text, and the `TestBeamModes` rows.
  - Adding `HubMaxRunsKey` to `hubgeom.BoardSettingKeys` (so a write refreshes the board) is forced by G2: a shown value must refresh on write.
- **C6. Formatting commit** `42e870253` (comment line breaks, gofmt) → forced by C1–C5.

No range commit carries a `Pattern-Departure:` trailer.

**Findings**

1. **LOW · scope · `internal/boardengine/beammodes.go:254`.** The cap lands on the hub line under the Settings table, beside the gate slots, not in the table beside each beam's max runs as G2 asks.
   - The change description's "Design decisions" gives the writer's own reason. It is not a parent-recorded call, and the record holds no added entry licensing the placement.
   - Evidence: `decision-record.md:16`, "The README's Settings table shows the hub cap beside each beam's"; the diff at `004-internal-boardengine.diff:44-47`.
   - Fix: either add a hub-cap cell beside the max-runs cell of each table row, or leave the code and let the parent rule on the placement.
2. **LOW · scope · `internal/dobbyengine/starts.go:166`.** An open front task starts past `beam.hub_max_runs`, because the check is skipped when `pastMaxRuns` is set.
   - G1 asks that every dobby check the hub cap "before a start". No decision licenses widening the front task's existing `beam.max_runs` exemption to the hub cap.
   - The exemption is stated at `starts.go:102-103` and `view.go:112`, and pinned by the `AnOpenFrontTaskStartsPastAFullHub` row (`starts_test.go`).
   - Evidence: `decision-record.md:15`; `starts.go:166` (`if !pastMaxRuns && d.deps.HubSlots != nil`).
   - Fix: check the hub cap for the front task too, or have the parent rule the exemption in scope.

Tool calls: none.
