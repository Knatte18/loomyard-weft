```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's Goal points and the record's `Added after Discussion` entries.

**Per change → decision**

1. `internal/dobbyengine/config.go` and `template.yaml`: the `intake_interval_min` key (default 60, at least 5) and the `triage_wait_h` key (default 24, at least 1), with the minimum checked per key. Traces to D3 and D6. The `config_test.go` rows are forced by these keys.
2. `internal/dobbyengine/intake.go` (`intakeStep`, `concludeIntake`, `intakeRunning`, `listIntake`, `startIntake`, `readIntakeOutcomes`, `intakeLine`, `IntakeDeps`, `IntakeState`). Traces to D1's use in the dobby, D3 whole and D4 whole. The sites also cover the Goal's "Exports" point.
3. `internal/dobbyengine/triage.go` (`TriageState`, `advanceTriage`, `triageGapBound` with `triageGapFactor`, `postTriage`, `triageLine`, `NoteView`). Traces to D6 and F21.
4. `internal/dobbyengine/state.go` (`Intake` and `Triage` fields). Traces to D3 and D6.
5. `internal/dobbyengine/loop.go` (the `Deps.Intake` field, the episodes, the `intakeStep` call in `tick`) and `geometry.go` (`IntakeRecord`, `IntakeReports`). Traces to D3, D4 and D6.
6. `internal/dobbyengine/seam_enforcement_test.go`, which allows the `intakeagent` import. Forced by change 2.
7. `internal/dobbyengine/doc.go`, the intake and triage section. Forced doc for changes 2 and 3.
8. `internal/beamcli/dobbyintake.go` (`hubIntakeDeps`, `unrecordedOpenIssues`, `bugNotes`, `bugLabel`) and the `dobbydeps.go` wiring for the prime only. Traces to D1 (one fresh `ReadOpenIssues` per listing), D3, D4 and D6 (the bug-note definition through `LookupAutonomy`).
9. `internal/battencli/dobbywire.go` `IntakeShuttle`, moved out of `boardcli` (`newIntakeShuttle` removed). The `intakestart.go` import and call edits go with it. Forced by change 8: the dobby has to start the agent through the shuttle the verb uses.
10. `internal/hubgeom/dobbygeom.go` (`IntakeReportDir`, the geometry's intake paths) and the `intakestart.go` use of `IntakeReportDir`. Forced by change 5 and by sharing one path with the verb.
11. `internal/intakeagent/agent.go` `ReadReport` (split out of `Conclude`) and its `doc.go` line. Forced by D4: the line names the outcomes before the record clears.
12. `internal/boardengine/beammodes.go` (`IntakeIntervalMin` and `TriageWaitH` on `HubSettings`, the intake row, `intakeText`, `AutonomyFullText`), `doc.go`, and `beammodes_test.go` `TestRenderToDisk_ShowsTheIntakeRow`. Traces to D11.
13. `internal/hubgeom/beammodes.go`: `readHubSettings` reads the two keys, `BoardSettingKeys` lists them, and `autonomyTexts` uses `AutonomyFullText`. Traces to D11. `BoardSettingKeys` is forced so a config write to either key redraws the board (`internal/configcli/configcli.go:830`). The fixture edits in `beammodes_integration_test.go` are forced.
14. `docs/overview.md`, three paragraph edits. Forced doc for D3, D4, D6 and D11.

No change traces to nothing.

**Per decision → changes**

- D1's use in the dobby (fresh trust read per listing; agent started over trusted issues alone): changes 8 and 2.
- D3 whole: changes 1, 2, 4, 5 and 8.
- D4 whole: changes 2, 5, 8 and 11.
- D6 whole: changes 1, 3, 4, 5 and 8.
- D11 whole: changes 12 and 13.
- Exports (intake start, intake conclusion and triage-line sites): `startIntake`, `concludeIntake`, `postTriage` in change 2/3.
- F21 (full-left set to the last full tick; gap rule on every recording tick; named gap bound): change 3. `advanceTriage` sets `FullLeft = last.Start`, and the gap rule is not gated on `triage`. The bound is `triageGapFactor * max(idleCeiling, probe)`, which matches the Goal's "twice the longer of idleCeiling and the probe interval".
- F22 (D9 replay losses from `Bolt.Push`/`PushRecorded`, `syncBoard`/`pushOwnerCommit`, `pullBoltForCatchUp` in `internal/battencli/catchup.go`): no change builds it. F22 amends D9's replay-loss bullet. This entry's Goal never delivers D9, and its `## Decisions` holds no D9. So F22 adds nothing to this entry's scope, and the omission is no scope finding. The summary states that the catch-up push belongs to the hub-event-record work. This answers the focus entry: the only `battencli` change is `dobbywire.go`, and that is in scope.

**Findings**

1. MEDIUM, scope
   - **Location:** `internal/dobbyengine/triage.go`, `advanceTriage`, the `chainBelow` term (diff piece 007, lines 230–233).
   - **Summary:** The "created before the last tick, not a bug note on it" hold runs at every level. The record runs it only "on a triage tick", so the diff holds notes the amended entry would list.
   - **Detail:**
     - D6 (decision-record.md:92–95) puts this rule under "On a triage tick it also puts in the held set". F21 extends only the gap rule to every recording tick (decision-record.md:125).
     - In the code, `chainBelow` is not gated on `triage` (007:230), and the doc says "The first two rules run at every level" (007:198).
     - Concrete divergence: the prime is at `true` and a note dated before the full-left time becomes a bug note between two below-full ticks. The code holds it at the next below-full tick. Under the record, the triage tick after the return to full would find it a bug note on the last tick and list it.
     - The change description names this as a writer's choice ("stricter than the rule as first stated", summary.md, Design decisions). No commit trailer and no added entry licenses it.
   - **Fix:** gate `chainBelow` on `triage`, or have the parent record the stricter rule.

No other scope findings. No `Pattern-Departure:` trailer is on any commit in the range (`git log` output), and none was needed.

Outside this lens: when `hubIntakeDeps` fails, `beamcli` leaves `Deps.Intake.Level` nil, which turns off conclusion too, though D4 asks for conclusion at every level. The correctness and handler reviews own that.

Tool calls:
- `grep BoardSettingKeys` callers and doc: to check whether adding the keys in `hubgeom` is forced by D11 or unrequested. The manifest did not hold its consumer.

No throwaway repository was created.
