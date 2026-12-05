```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F2, F3, F4, F5, F7, F8, F9, and F1 under path a), from the fix-proposal lens.

Proposals I checked:
- F1 (path a): the board passes the created slug as released before `applyDraftRule`, and the guard refuses a task in a live project. I could build no case where this fails.
- F2: I could build no case where this fails.
- F3: I could build no case where this fails.
- F4: I could build no case where this fails.
- F5: I checked whether `advanceTriage` drops a skipped note from the seen set. It drops only notes the reading no longer holds (`gone`, `internal/dobbyengine/triage.go:164-168`). A skipped note is still a note in the reading, so it stays seen and the fix holds.
- F7: I could build no case where this fails.
- F8: one finding, below.
- F9: I could build no case where this fails.

**F8 — MEDIUM.** The D1 Bound line the fix added says: "The board's write lock orders the two writes, and D5 refuses the later one, since its note no longer loads as a note; when the orch wrote first, the agent reports that note `gone`."
- **Summary:** D5 refuses the later write only when the triage strand writes second. When the agent writes first, nothing in D5 refuses the orch's later write.
- **Evidence:** D5 opens "the triage strand may make only two kinds of write", and a strand the triage record does not name only gets "writes nothing, with the way forward to end the strand". So D5 governs only the strand the record names, and the orch is not that strand.
  - When the agent writes first, its merge removes the listed notes and leaves the kept note as a darn task.
  - The orch's sweep then meets a task or a missing slug. Only the board's own checks stand in its way, such as a failed merge or promote of a slug that is gone, or an upsert that creates the slug afresh. No D5 rule applies.
- **Proposed change:** the sentence should name both orders:
  - The agent's write after the orch's is refused by D5's loaded-as-a-note rule, and the agent reports the note `gone`.
  - The orch's write after the agent's meets a task or a removed note. The orch's sweep re-reads each note with `lym board get` first, as `role-autonomy.md` asks, and drops it.
  - Or D1 should say which board check stops the orch's write in that order.

Tool calls:
- Read `internal/dobbyengine/triage.go:140-178`. My context lacked how `advanceTriage` prunes the seen set, which F5's proposal rests on.

I created no throwaway repositories.
