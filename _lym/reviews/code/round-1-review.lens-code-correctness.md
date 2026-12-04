```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran concrete inputs through each function and branch the diff adds or changes.

**Cases run**
- `ChooseMachine` with `p.Farm == nil`: it returns `MachineLocal` before the history is built. Correct.
- `newRunHistory` with a record whose `Start` equals `since`: `Before` is false, so the record is kept, as the doc's "at since or later" says. Correct.
- `newRunHistory` with a zero `Placement.Now`: `since` is the zero time minus 24 h, and every record is kept. The one production caller sets `Now` from `choiceNow`, which is `time.Now` (`internal/gatecli/run.go:576`). Correct.
- `newRunHistory` with a zero `Start` and a real `Now`: the record is dropped. Every writer sets `Start`: `tierrun.go:402`, `farmattempt.go:532`, `build.go:83`, `copies.go:73/140`. Build and carried records are filtered out anyway. Correct.
- Farm records against local records: both take `Start` from the caller's clock (`granted` at `farmattempt.go:532`, `end.started` at `tierrun.go:402`), so they compare in the same terms as `Now`. Correct.
- A run that started 25 h ago and ended 23 h ago is dropped. No tier outlives its timeout of 60 min or less, so this loses nothing. Correct.
- The farm's key runs are older than a day, and its recent tier runs are under other keys: farm figure is the median of the other keys, 7 s. This is the intended pick, but the figure is wrong as the run's expected time. See finding 2.
- Neve's key runs are older than a day, and its recent tier2 runs are under other keys: local figure is about 7 s. This gives a wrong pick. See finding 1.
- `localWait` with a holder or waiter whose tier has no run in the last day on either host: expected time is 0, so the slot frees now. This is a wrong result. See finding 3.
- A record crossing the 24 h line during a long wait: the records are read once per `placeTier` while `Now` advances, so a figure can shift during the wait. The move margin damps it. Negligible.

**Findings**

1. **MEDIUM, design.** Location: `internal/gateslot/chooser.go:308-313` (`newRunHistory` bound), together with `hostFigure` at `chooser.go:336-341`.
   - Once the farm takes the whole Finalize tier2 runs, Neve's own `finalize` tier2 runs age out within a day.
   - Neve then has fewer than 3 runs of the key, so its figure falls back to the median of its latest 20 tier2 runs under every key. Those are its short targeted runs: the run log holds 184 local non-finalize tier2 runs from 2026-12-02 to 12-04, median 7 s.
   - The next whole run is weighed at about 7 s here against about 100 s on the farm, so it goes to Neve. That repeats until Neve again holds 3 `finalize` runs within the day, which is about 3 whole runs a day.
   - Before the diff, Neve's figure of about 350 s from older runs stood, so the farm won.
   - This is the mirror of the lock-out the diff fixes, and it contradicts the aim that a whole Finalize tier2 run picks the farm unless the farm is down or busier.
   - Evidence: `chooser.go:336-341`, and a jq count over `_bolt/.lym/gate/runs/2026120[2-4]*-tier2-*.json`.

2. **LOW, design.** Location: `internal/gateslot/chooser.go:221`, where `farmRun` from the fallback becomes `Choice.FarmRunTime`.
   - With the farm's key runs aged out, `FarmRunTime` for a whole Finalize tier2 run is the 7 s median of the farm's targeted runs, against about 100 s actual. It is 0 when the farm had no tier run that day.
   - That figure is sent as the lease's `ExpectedSeconds` (`internal/gatecli/farmchoice.go:282`).
   - Every other weighing's `farmWait` reads that holder or queued request as ending within seconds (`chooser.go:287`, `chooser.go:298`). Concurrent whole runs therefore pile onto a farm that is busier than estimated.
   - This lasts until the farm has 3 runs of the key within the day.

3. **LOW, design.** Location: `internal/gateslot/chooser.go:269` and `:277` (`localWait` through the bounded history).
   - A local holder or waiter whose tier and key had no run on either host in the last day now gets an expected run time of 0.
   - So a held slot reads as freeing now, and a waiter reads as taking no time. Before the diff it took its older figure.
   - This underestimates the local wait and biases the pick toward Neve.
   - tier3, for example, ran only on 11-29 and 12-03 (the handler's run-log listing).

Tool calls:
- One jq count of local tier2 runs under keys other than `finalize` in `_bolt/.lym/gate/runs`. My context had only the `finalize` and septim records, so it lacked Neve's other-key tier2 run times needed to evaluate case "Neve's key runs older than a day".

No throwaway repositories were created.
