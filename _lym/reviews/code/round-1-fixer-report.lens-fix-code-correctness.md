```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F5 change set.

I found no wrong result, broken caller or vacuous test. I traced the new refusal in `changeEntry` through these cases:
- A Preflight body edit onto a Beam-Await origin is refused.
- A parent that already held the record passes.
- If origin also changed the body, the local change is reported lost and `incoming.Body == origin.Body`, so there is no refusal.
- From Finalize on, `checkRunLocks` refuses first.

`removeEntry` changes no body. The parent's red-check runs show each new row failing with its defect in place.

Two stale or overstated texts:

1. **LOW**: the doc comment of `ProjectRecordLockedError` (`internal/boardengine/runlock.go`), reached by the new `return label, &ProjectRecordLockedError{...}` in `replay.go`.
   - It says "Only a write from a session other than the operator's or an orch's gets it."
   - The replay now returns it with no session at all. That includes an operator's or orch's edit made at Preflight and replayed onto a record-held origin.
   - Its `Error()` text, "its body takes no edit from this session", then shows in a replay refusal to a writer who may in fact make the correction with `lym board upsert`.

2. **LOW**: the new comment in `changeEntry` ("The local write checked its writer only when the entry already held its project record in the commit's parent") and the new sentences in `doc.go` ("Its body change passes only when the commit's parent already held the project record. The local write of such a change judged its writer.").
   - A board commit is not one write: `commitDirty` commits whatever is dirty, so several writes can share a commit. The parent state is then not necessarily the state the local write judged.
   - For example, the parent is at Preflight, one write moves the status to Record-Write, and an operator then corrects the body. The writer was checked, yet the replay treats it as unchecked.
   - The reverse takes a goto to Preflight, an unchecked edit and a return, all before one commit.
   - Both cases are narrow.
   - `doc.go`'s "passes only when" also holds only for an origin that has the project record. Onto a record-free origin, the change passes whatever the parent held.

Tool calls: none.
