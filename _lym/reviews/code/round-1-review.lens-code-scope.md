```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Per change → decision**

- **C1** (`internal/gateslot/chooser.go:94-105`, `:204-208`): `Choice` gains `LocalRunTime`, `LocalWait` and `FarmWait`, and `ChooseMachine` fills them. The pick logic is unchanged. Traces to A1 (the run-time figures and both waits) and A3. It stays within A6 ("no blind change to the chooser").
- **C2** (`chooser.go:83-174`): adds `Machine.String`, `PlacementRecord`, `ChoiceRecord`, `QueueEntry` and `Placement.Record`. Traces to A3 (the chooser's inputs and the farm's queue report go into the run record).
- **C3** (`internal/gateslot/runlog.go:159-162`): adds the `RunRecord.Placement` field. Traces to A3.
- **C4** (`internal/gateslot/budgetrecord.go` new; `runlog.go` loses the budget types; `cmd/lym/filelength_test.go:45` ratchet 1089→1038): forced by C3. `runlog.go` is a ratcheted file over the cap, and PATTERN-file-length says a listed file may only shrink, so it had no room for the new field.
- **C5** (`internal/gatecli/farmroute.go:165-223` `placeRun`/`notePlacement`; `run.go:629-647`): traces to A1 (log at Info at every placement) and to board-entry Idea point 2, "log the bar's cause at every placement, also under auto".
- **C6** (`internal/gatecli/farmchoice.go:104-110`, `:186-211`, `:314-324`): `placeTier` keeps the last weighing, and `weighMachines` and `placed` carry it. Traces to A1 and A3.
- **C7** (`farmchoice.go:345-359` `localPickLine`/`roundedSeconds`): traces to A2 (a stderr line whenever `placeTier` keeps a run local under auto).
- **C8** (`internal/gatecli/run.go:553-554` field, `:618` defer, `:811` in `writeRecord`): traces to A3.
- **C9** (`internal/gatecli/doc.go:516-517`; `internal/gateslot/doc.go:89`): forced by C5, C7 and C2, whose behaviour made the old doc sentences stale.
- **C10** (`internal/gatecli/farmchoice_test.go` `TestPlaceRun_ARunKeptOnThisMachineSaysWhy`): traces to A4 (red-first: a run the chooser keeps local must print and log why).
- **C11** (`internal/gateslot/chooser_test.go:259-268`, commit `6acd00b5b`): forced by C1, since the new `Choice` fields break the old struct comparison.
- **C12** (commit `c9f772a5e`, comment line breaks in `farmchoice_test.go`, `farmroute.go` and `runlog.go`): forced by the comment lint over lines C5, C3 and C10 added.
- **C13** (`internal/gatecli/test_integration_test.go:2077`, `:2085-2086`, commit `72e1b0aca`): tier timeout raised from 500ms to 3s in `TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot`. Traces to no decision. It touches no file or path the other changes touch, and the commit carries only a `Loosened-Check:` trailer, with no `Pattern-Departure:`.

**Per decision → changes**

- **G1** (Idea point 1, "Find the `farmBar` branch … let them reach the farm"): no change builds it. The parent's Added-after-Discussion entry replaces it ("Option A", "chooser fix later", "No blind change to the chooser"), and that entry wins, so this is no finding.
- **G2** (Idea point 2, "Log the bar's cause at every placement, also under auto"): built by C5.
- **A1** (Info trace with the bar cause, the `placeTier` cause, or the pick with both finishes, run times and both waits): built by C1, C5 and C6.
- **A2** (stderr line whenever `placeTier` keeps a run local under auto): built by C5 and C7.
- **A3** (the chooser's inputs and the farm queue report in the tier run record): built by C1, C2, C3, C6 and C8.
- **A4** (red-first test): built by C10.
- **A5** (file a board note for the chooser fix): no code change is expected. The note lives on the board, outside the committed diff, so this lens cannot see it.
- **A6** (no blind chooser change): held. C1 changes only the `Choice` struct and its fill; `pickMachine` and the finish arithmetic are unchanged.

**Findings**

1. **LOW, class `scope`**, `internal/gatecli/test_integration_test.go:2086`: the tier-timeout unit change in `TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot` (500ms→3s, commit `72e1b0aca`) traces to no decision in the amended entry. No traced change forces it either: the test exercises the timeout kill path, which the placement changes do not touch. Its trailer is `Loosened-Check:`, which may excuse the loosening but does not license the scope. Evidence: diff piece `002-internal-gatecli.diff` lines 385-407, and `git show --stat 72e1b0aca`, which touches only this file. If the gate failed on this test in this run, the change was needed to land, and the handler may rule it forced.

No other findings.

Tool calls:
- `git show --stat` of `c9f772a5e`, `72e1b0aca` and `6acd00b5b`: to see which files each follow-up commit touched, which the diff pieces do not split by commit.

No throwaway repositories created.
