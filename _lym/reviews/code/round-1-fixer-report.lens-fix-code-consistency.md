```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F5 change set.

Findings whose set I left unchecked: none.

**1. MEDIUM: the `ProjectRecordLockedError` doc and message no longer match the new replay refusal**
- **Changed text:** the new refusal in `internal/boardengine/replay.go` `changeEntry`, which returns `&ProjectRecordLockedError{...}`.
- **Summary:** the replay now returns this error whatever the writer was, but its type doc was left unchanged.
- **Evidence:**
  - `internal/boardengine/runlock.go:136` says "Only a write from a session other than the operator's or an orch's gets it."
  - The new condition reads no writer. An operator's or orch's body edit made while the commit's parent stood at Preflight, replayed onto a record-held origin, gets the error too.
  - Its `Error()` then says "its body takes no edit from this session". It sends that operator to "the operator or an orch" for a wording correction.

**2. LOW: the new `doc.go` sentence states a narrower pass condition than the code**
- **Changed text:** `internal/boardengine/doc.go`, "Its body change passes only when the commit's parent already held the project record."
- **Summary:** the change also passes whenever origin's entry holds no project record, whatever the parent held.
- **Evidence:** the refusal in `changeEntry` also requires `ProjectRecordHeld(origin)`. The sentence needs the condition "onto an origin entry that holds the record".

Tool calls:
- `grep` over `internal`, `contracts` and `docs` for body-lock wording: my context held only a narrower search. The output was too large and only its preview was usable.
- `grep` for `RecordWarning` and replay-lock mentions: my context did not hold the sites outside `boardengine`.
- `grep` over `contracts`, `docs/overview.md`, `boardcli` and `boardserve` for the old "body takes no edit" claim (F2 and F5 sets): needed to replace the truncated first search.

No throwaway repository created.
