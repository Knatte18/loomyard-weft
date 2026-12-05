```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over this round's change set (F1–F7 code and the added tests).

**BLOCKING: `reportflush.go#unreportedEvents` with `dobbyreads.go#DobbyTasks`, `view.BoardParent = ParentBeam(...)` (F1). When a beam is marked done, the prime re-mails batched events the beam's dobby already reported.**

Concrete run:
1. Member `m` of beam project `x` lands at 10:00. Its landing is batched with `Beam: "x"`.
2. `x`'s dobby flushes it at 10:30 and records the id in `x`'s own report mark.
3. `x` later lands and its entry reads done, while `m` is still on the board.
4. On the prime's next flush, `ParentBeam(tasks, "m")` skips the done `x` (`parentbeam.go`, `!isDone(project)`) and returns `""`. `DobbyTasks` maps that to the prime's worktree name.
5. `reportScoped` takes the board parent over `event.Beam`, so it answers true for the prime.
6. The prime's `mark.Reported` never held the id, and the event is stamped after the prime's `mark.Since` (its mark's creation, possibly days earlier). The event is therefore listed again.

This repeats for every batched event of every member of `x` still inside the record's retention and newer than the prime's mark.

- **Regression:** before the fix, production left `Parent` empty for non-released entries. The scope fell back to `event.Beam == "x"`, so the prime did not list these events.
- **Contract broken:** the change description and the decision record both say each batched event is reported once.
- **Review's open point:** this is the case F1's `fix` marked "Unverified". Scoping to the next open beam is only right for events the done beam never reported, and the marks are per worktree, so the prime cannot tell which those are.
- **Test gap:** no row in `reportflush_test.go` marks a beam done. The harness sets `BoardParent` by hand and `dobbyreading_test.go` covers only an open beam, so both pass with this defect.

Nothing else to report from the other changed paths (F2 park and gate-hold recording, F3, F5, F6, F7). The five red-check breaks in the transcript each failed their test.

Tool calls: none.
