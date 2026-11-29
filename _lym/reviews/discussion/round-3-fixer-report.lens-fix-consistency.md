```yaml
lens: fix-consistency
outcome: reported
```

I checked the fixer's changes to `_lym/discussion/decision-record.md` for agreement with the rest of the record (fix-consistency lens).

1. MEDIUM. The new park-mark goto admission and the new resume interval contradict each other.
   - **Changed text:** the D6 bullet "Under the run lock, it lets `shedengine.Goto` move a running run whose committed plan-ahead record holds a park mark", and the new "is resuming from the resume pass's spawn to the committed clear of the park mark" bullet.
   - **Summary:** the admission also covers a resuming run whose driver is live, so a goto can move a run while its resume pass is driving it.
   - **Evidence:**
     - F1's change keeps the committed mark set while the resume pass's driver is at work.
     - The admission tests only "committed plan-ahead record holds a park mark".
     - `internal/shedengine/doc.go:38` says "the run lock is free between a step-driven driver's steps", so taking the run lock does not exclude that driver.
   - **Needed:** the admission should also require that no resume pass is in flight and no driver lock is held, or state why moving a run mid-resume is safe.
2. MEDIUM. One acceptance criterion was not updated to match the new slot rule.
   - **Changed text:** the D6 bullets "A run judged `Parked` takes no slot ... while `boardengine.Dependencies.Pending` ... lists a dependency" and "the run takes a slot under `beam.max_runs` and gets no second resume".
   - **Unchanged twin:** the Tier0 D6 criterion "a `Parked` run takes no slot under `beam.max_runs`, gets no pass and no dead-driver notice."
   - **Summary:** that criterion still says no parked run takes a slot or gets a pass, while the new D6 text gives a resuming parked run, with nothing pending, both. The new tick criterion beneath it expects the opposite ("counts the run under `beam.max_runs`").
   - **Needed:** the criterion should say "with a dependency pending".
3. LOW. The goto clear-failure path departs from what the existing hook does.
   - **Changed text:** the clear-paths bullet "a clear that fails fails the goto after the move, with the way forward of running the same goto again".
   - **Summary:** the loom hook this would extend never fails a goto once the move is written, and the record does not say it reverses that.
   - **Evidence:** `internal/loomcli/gotoresume.go:23` says "A failure is logged and never fails the goto, since the move is already written".

Tool calls:
- `grep "run lock" internal/shedengine/doc.go`: to check whether the run lock excludes a live step-driven driver; my context held only `goto.go`'s lock comments.
