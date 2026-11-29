```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal lens: I challenged the proposals for F1, F2 and F3 as the fixer carried them out, looking for a concrete case where each proposed change goes wrong.

**MEDIUM: F3's goto admission also admits a goto while a live driver is at work.**
- Changed text: D6's new bullet, "Under the run lock, it lets `shedengine.Goto` move a running run whose committed plan-ahead record holds a park mark."
- The case: the D6 change for F1 says the committed mark stays from the resume pass's spawn until D5 step 3 commits its clear, and a driver is at work during that time. A goto in that window passes the new admission and moves a run that a live driver is driving.
- Evidence: `internal/shedengine/doc.go:37-39` says "Goto refuses a running run. It does so because the run lock is free between a step-driven driver's steps; and nothing else tells a live driver from a crashed one."
- The admission needs a second condition, such as no held driver lock and no resume pass in flight, so it only moves a run that is parked and driverless.

**MEDIUM: F1's respawn-count reset removes the bound on a resume that keeps dying.**
- Changed text: D6 "How it resumes", "Batten passes the flag to its Run-Shed row, which then spawns the inner `lym loom start` whatever its respawn count says, and resets that count."
- The case: a parked run with nothing pending whose `lym loom start` bootstrap dies every time. Each tick finds no pass in flight and no driver lock held, so it resumes the run again. Each `--resume-parked` pass resets the count and spawns again, with no limit. D6 also says "its run notices skip it", so the dead-driver notice that normally ends this loop never fires.
- Evidence: `internal/battenshed/innerrun.go`, where the respawn cap's comment ends "The dobby's driver-dead notice names the cap."; record D6, "The dobby's pass planning, outside the resume, and its run notices skip it."
- A bound is needed, such as a cap on consecutive resumes with no status write between, or a dead-driver notice for a resuming parked run.

**MEDIUM: F1's resume rule can loop when step 3 is Stuck before its clear is committed.**
- Changed text: D6, the dobby "resumes a parked run for which `boardengine.Dependencies.Pending` … lists none, and whose resume pass is not in flight and whose driver lock is not held".
- The case: D5's preamble says "Each step below that writes a mark commits it with the step's own change". So step 3's park-mark clear commits together with the merge. When step 3 refuses the merge (B's HEAD is not an ancestor of the tip), the row is Stuck but the committed HEAD still holds the park mark.
- `Parked` is ordered above Halted, so `runfsm.Judge` reads the blocked run as Parked. Once the pass exits, nothing is in flight and nothing is pending, so every tick resumes it again. The Stuck's way forward is never shown to the parent as a halt.
- Evidence: record D6, "placed in `order` … above Halted"; D5's preamble on commits; D5 step 3, "Once none is pending, it clears the park mark… It refuses to merge when…".
- A fix would commit the clear on its own before the merge, or have the resume skip a run whose shed state is blocked.

No proposal-level case found against F2's merged-tip rule or its capture and defer admissions.

Calls made:
- `grep` for "run lock" in `internal/shedengine/doc.go`: I needed to know whether goto's running refusal guards against a live driver, and my context did not have the engine's reason for that refusal.
- `sed -n 30,50p internal/shedengine/doc.go`: to read that reason in full.
