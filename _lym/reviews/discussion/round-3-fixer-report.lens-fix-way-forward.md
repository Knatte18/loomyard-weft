```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward, checking that every way forward the fix added can be carried out from the state it names and makes progress.

**[MEDIUM] Retrying a goto whose park-mark clear failed does not clear the mark.**
- **Changed text:** D6's clear-paths list says "a clear that fails fails the goto after the move, with the way forward of running the same goto again, which finds the run paused and clears the mark".
- **Why the retry fails:** The same bullet ties the clear to "a goto out of a `DependencyAwait` row". After the failed clear the move is already written, so the run sits paused at the target, such as Plan-Write. The retry is a goto from Plan-Write, so the stated rule does not clear the mark on it.
- **What follows:** The run reads Paused, since D6's order puts Paused above Parked. After `lym loom resume` it reads Parked at a row that never clears the mark. The dobby then either closes it, if a dependency is pending, or re-resumes it with `--resume-parked` on every pass, and nothing makes progress.
- **Evidence:** `internal/shedengine/goto.go` writes the move before `Admitted` runs (`req.Admitted` is called after the write at lines 154-158). The same-row retry is not refused, because `CheckGotoTarget` refuses only a target past the current row (goto.go:183).
- **Repair:** The hook should clear any park mark the record holds whatever row the goto leaves, or the way forward should name another step.

**[MEDIUM] A resume that ends Stuck before the park mark's clear is committed gets resumed forever.**
- **Changed text:** D6 says a parked run with nothing pending "takes a slot under `beam.max_runs` and gets no second resume" only "while its resume pass is in flight … or its driver lock is held". It also says the dobby resumes a parked run "whose resume pass is not in flight and whose driver lock is not held".
- **The case:** D5 step 3 refuses the merge when HEAD is not an ancestor of the upstream tip. D5 says each step's mark is committed "with the step's own change", so with no merge the clear may not be committed. Then:
  - The run is halted at Dependency-Await with its committed park mark.
  - No pass is in flight and no driver lock is held.
  - D6's order puts Parked above Halted, so it reads Parked with nothing pending, and the dobby re-resumes it on every pass.
- **Why nothing makes progress:** Run-Shed never respawns a halted child, and the halt's own way forward, `lym loom resume`, is refused because a hand resume does not set `Park` aside.
- **Evidence:** D5 step 3 text; D6 "`lym batten run` without the flag and `lym loom resume` do not set `Park` aside"; `internal/battenshed/innerrun.go` doc comment "A halted or done child is never re-spawned".
- **Scope:** The clear's timing predates this fix. The new interval rule is what leaves this state unbounded, because it promises "no second resume" only while a pass or driver is live.

The other ways forward the fix added hold:
- **Capture halt at Dependency-Await:** The ways forward (`lym drift capture` / `lym drift defer`, then `lym loom resume`) are reachable once both admissions take the `CaptureHaltPrefix` halt, which `internal/driftengine/capture.go:25` and `baseline.go:22` confirm Drift-Baseline already uses.
- **Skip on resume:** The skip after a passed capture or a deferred scope leads on to step 5.

Tool calls:
- One grep of `CaptureHaltPrefix` uses and of `CheckGotoTarget`'s refusal. My context lacked how capture halts are prefixed and whether a goto to the current row is admitted.
