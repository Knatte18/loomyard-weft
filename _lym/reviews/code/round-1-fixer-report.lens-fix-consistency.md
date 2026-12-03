```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F2/F3 change set for agreement with its surroundings.

1. **MEDIUM**: `internal/dobbyengine/doc.go`, catch-up bullet (a run owned elsewhere and detached "is listed as Detached"), next to the unchanged "The dobby posts one notice for each run a successful catch-up lists as Detached". The beam dobby's hand-over catch-up does not do that. `handover.go` `handOver` runs `if _, err := CatchUp(d.deps.CatchUp)` and discards the report, then calls `EndSubject` and `ArchiveOwner` and exits. Before the fix, a detached run owned elsewhere failed there and was logged (`catch-up failing:`), and the dobby stayed up. Now it is skipped with no notice and no log line. The new `CatchUpReport.Detached` entry for owned-elsewhere runs therefore reaches no reader on that path, or in `adoptcli/deps.go`, which also discards it.

2. **LOW**: `internal/dobbyengine/handover.go`, unchanged twins of the changed behaviour. The `handOver` doc says the catch-up "hands over each run another machine owns: its processes end, its local tips go under owner archive tags and its local pair is removed". The `doc.go` loop bullet says "A beam dobby whose owner reads as another machine hands its runs over through the catch-up, … and exits". Neither holds for a detached run, whose processes may be ended by `EndSubject` but whose pair stays and is not handed over.

3. **LOW**: `internal/dobbyengine/catchup.go`, `CatchUpReport.OwnedHere`: "the runs this machine owns, the pushed and detached ones included". `Detached` now also holds owned-elsewhere runs, which are deliberately not in `OwnedHere`, so "detached ones included" needs "those owned here".

4. **LOW**: the `doc.go` catch-up bullet ("its push or hand-over waits for a later push or catch-up once its branch is checked out again") and the new notice in `catchupwait.go`, against the unchanged `oweHandOverCatchUp`. `d.handedOver[slug]` stays set while the run still lists as hand over, so checking the branch out owes no catch-up from that trigger. The hand-over waits for an unrelated trigger (start, sleep, a pass exit) or a rejected push. The function's doc, "A run another machine took while its pass was in flight here is handed over that way, and its processes end", has no detached exception.

Tool calls: one `grep` over `contracts`, `pattern`, `internal` and `docs` for other wording about detached runs in the catch-up, because my context did not show whether twins existed outside the files read. It turned up no further twin.

No throwaway repositories created.
