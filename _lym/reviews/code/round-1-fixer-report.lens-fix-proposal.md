```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the proposals the fixer carried out as proposed (F2, F3).

**1. MEDIUM: F2, the new `run.OwnedElsewhere && run.Detached` case in `internal/dobbyengine/catchup.go`, and "waits for a later push or catch-up" in `doc.go` and the `reportDetached` notice.** A skipped hand-over has no trigger once the branch is checked out again.
- `oweHandOverCatchUp` (`catchupwait.go`) sets `d.handedOver[slug] = true` the first time the run lists as hand-over, and owes no further catch-up while it still lists that way.
- The skipping catch-up now succeeds, so `catchUpOwed` clears.
- A run answering `AnswerHandOver` gets no pass, so no exit 77 re-owes it.
- Case: another machine takes run r1 while its pair here is hand-detached. The catch-up lists r1 as Detached and the operator checks the branch out. r1 stays un-handed-over, with its pair and any live processes here, until a dobby start, a sleep, an unrelated pass exit or a hand-run `lym batten run`.
- Before the change, the failed catch-up stayed owed and retried with backoff, so the hand-over completed on its own after the checkout.
- The notice's way forward ("a later push or catch-up does what the run still owes") names no step the operator can rely on to happen.
- Where a takeover entry exists and the pair has no owed transition tip, `HandOver` might also have succeeded on a detached pair (`readOwedTip` reads `CurrentBranch` only when `owed.Tip != ""`). The skip now leaves that run's processes running too.

**2. MEDIUM: F2, the same case as seen by the beam dobby's `handOver` (`internal/dobbyengine/handover.go`).** The beam dobby now exits with a detached run not handed over, and posts no detach notice.
- `handOver` runs `if _, err := CatchUp(d.deps.CatchUp)` and discards the report, so `reportDetached` never runs on this path.
- With the skip, `err` is nil, so it goes on to `EndSubject` and `ArchiveOwner`, then returns true and logs "stop: another machine owns this beam".
- Before the change, `HandOver`'s push failed, `handOverFailed` logged it, and the dobby stayed up and retried at each probe tick.
- The prime's dobby has such a pair in its catch-up scope (`pairsUnderForeignBeams`). Its `oweHandOverCatchUp` reads only its own listed runs, though, so a foreign beam's member does not owe it a catch-up. The pair waits for an unrelated trigger, and nothing tells the operator unless one comes.
- The `handOver` doc comment ("the catch-up from origin, which hands over each run another machine owns: ... its local pair is removed") and `doc.go`'s "A beam dobby whose owner reads as another machine hands its runs over through the catch-up ... and exits" are now untrue for a detached run.
- A possible fix is for `handOver` to treat a non-empty `report.Detached` as a failed step, or at least to call `reportDetached` before going on.

**F3 (`ReadHeadDetached`):** no findings. It performs the same `headRef` and marker reads as before. It drops only the `headCommit` and status reads, whose results `readRunForCatchUp` never used.

No further tool calls made, and no throwaway repositories created.
