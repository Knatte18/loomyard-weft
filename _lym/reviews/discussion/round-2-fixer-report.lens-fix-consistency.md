```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: checking whether the round-2 changes to D5, D6, D8, D9, the Constraints, the acceptance criteria and the support log still agree with the rest of the record.

**LOW — Scope's in-scope list leaves out the new fabric work**
- **Changed text:** D8 now says "The commit goes through a new `fabricengine` Bolt verb that commits a given path list under a board write lock its caller already holds". D9 now says "fabric returns the replay's lost and refused changes to its caller from its pulls and from `Bolt.Push` and `Bolt.PushRecorded` alike".
- **Summary:** the fix adds a new `fabricengine` verb and changes what `Bolt.Push` and `Bolt.PushRecorded` return. The Scope section's in-scope list names no `fabricengine` change, so it no longer covers what D8 and D9 now require.
- **Evidence:** the in-scope list in `_lym/discussion/decision-record.md` names `internal/hubissues`, `internal/intakeagent`, the dobby timer, the orch's role text, the board guard, `internal/hubevents` with its writers, Bolt replayer, pruning and `lym report digest`, the README row, and the glossary. None of these is a fabric verb or a fabric return change.

Every other sibling agrees with the changed text:
- **D5:** the new rule (verdicts recorded before any text is printed, fail closed) matches D1's carried untrusted verdict, D2's locked intake record and D5's own trust-read refusal.
- **D6:** the full-since rule matches the triage-stamp rule, D6's rationale, the support log's Q7 and the new acceptance row.
- **D8:** commit-in-hold matches the updated Constraints sentence, Q10's 5-second wait, D9's "D8's bounded wait" and `PATTERN-hub-events`.

Throwaway repositories created: none.
Further tool calls: none, because my context already held every file I needed.
