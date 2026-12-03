```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F2 and F3 changes.

1. **MEDIUM** — `dobbyengine/catchup.go`, new `case run.OwnedElsewhere && run.Detached`, and the `doc.go` catch-up bullets.
   A beam dobby handing over now exits past a detached member run, and posts no notice.
   - Input: the beam is owned elsewhere and one member pair is detached by hand.
   - `daemon.handOver` (`internal/dobbyengine/handover.go:76`) runs `if _, err := CatchUp(...)` and discards the report.
   - `CatchUp` now returns nil with the slug only in `Detached`, so `EndSubject` and `ArchiveOwner` run and the dobby returns true (exits).
   - `reportDetached` is never called on this path. This contradicts "The dobby posts one notice for each run a successful catch-up lists as Detached".
   - Before the fix, `HandOver` failed, a "catch-up failing:" line was logged, and the dobby stayed up and retried at each probe tick. Now the pair is left behind with no log line or notice from this dobby.
   - The prime's dobby covers such pairs (`DobbyPairSlugs`), but only when something else owes it a catch-up. `oweHandOverCatchUp` reads only its own listed runs, and these are the beam's.

2. **MEDIUM** — `catchupwait.go` notice ("check the task branch out again in that worktree, and a later push or catch-up does what the run still owes") and the `doc.go` text "its push or hand-over waits for a later push or catch-up".
   For an owned-elsewhere run, checking the branch out triggers nothing.
   - The first `AnswerHandOver` listing sets `d.handedOver[slug]` and owes one catch-up. That catch-up now succeeds with the run in `Detached`.
   - `oweHandOverCatchUp` (`catchupwait.go`) does not owe another while the run still lists as hand over with its pair present.
   - The run gets no pass, since its verdict is not act, so no pass exit owes a catch-up either.
   - The hand-over therefore waits for an unrelated trigger: a dobby start, a sleep, or another run's pass exit. Before the fix, the failed catch-up stayed owed and retried, so it completed soon after the checkout.
   - The notice does not say that a restart or another trigger is needed. The `CatchUpRun.Detached` comment ("waits until the branch is checked out again") implies the checkout is enough.

Checked with no finding:
- **Battencli pass:** for a detached run owned elsewhere, `catchUpRun` now returns nil, and `refuseByAct` still refuses it with `OwnedElsewhereError` on `AnswerHandOver`. Continue passes skip both, as before.
- **`catchUpSucceeded`:** adding `report.Detached` to the loop only repeats deletes for runs owned here, and is harmless for runs owned elsewhere.
- **`ReadHeadDetached`:** its head read and marker read match what `readDetachState` did for the two fields used, and both error paths return an error to `readRunForCatchUp`. It drops only the commit and status reads.
- **New `TestCatchUp` row:** the parent's red check showed it failing with the new case removed.

Tool calls made: none.
