```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the code the fix changed (fix-code-correctness lens).

1. **MEDIUM**: `internal/beamcli/dobbyautonomy.go`, `heldRoundReading` doc and error return (F11).
   - **Summary:** a malformed escalation record is now never held, and nothing makes lym read it again.
   - **Evidence:**
     - `internal/shedadapters/escalationfacts.go:68` says "A malformed escalation record, or a circling decision that does not read, is an error", so the failure can be permanent, not only transient.
     - `holdHeldRound` returns false on that error before `putHeld`, so `retryHeld` has no entry to retry.
     - The doc says "the round is read again", but that happens only if another notice of the same halt arrives.
     - Before the fix, this case was held with a held line.

2. **LOW**: `internal/autonomyengine/held.go`, `retryHeld` with a non-`Escalated` (`settle: operator`) halt.
   - **Summary:** an owed hold can be placed again on a run the operator has already resumed.
   - **Evidence:**
     - `tenderengine.Pause` writes the live pause entry before `req.Record()` and the session reads, and any of those can return an error (`pause.go:154-196`). `HoldOwed` then stays true although the entry is live.
     - If the operator runs `lym tender resume <slug>` while that error persists, the next tick calls `Hold` again.
     - Only `Escalated` halts re-check that the run still waits.

3. **LOW**: `internal/autonomyengine/release.go`, `release` (F3).
   - **Summary:** no test catches the lost-edge defect coming back.
   - **Evidence:**
     - The code builds `deps` from the fresh `bySlug[slug].DependsOn`. Building it from the plan-time list would still pass `TestModule_ReleasesTheDraftTasksAtFull`, because no row adds an edge between the plan's reading and the write.
     - This case was the defect itself and loses board data.
     - The `Level` callback already used for `raced` could add the edge.

The other changed paths held on the inputs I traced: the ownership-refusal mapping, the held-question dispatch, the dropped-ahead filter, the project-member cycle walk and `SweptAt`.

Tool calls:
- One grep/read of `internal/shedadapters/escalationfacts.go`, to see when reading the escalation facts errors rather than setting `Unreadable`; my context did not hold it.
