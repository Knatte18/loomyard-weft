```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F7 change set.

Findings whose set I left unchecked: none.

1. **MEDIUM** — `internal/weaverengine/verify.go:61-63`, the `RunDeps.DriftGate` doc (the fix left it unchanged).
   It states a behaviour that F2 and F4 removed.
   - It says: "An attempt that reports NEEDS_PARENT while that entry fails ends with no further re-prompt, and its stop waits for the parent's drift amendment."
   - Both now happen only when the need names `lym drift amend` (`asksForDriftAmend` in `strand.go`).
   - A `pass_on_cap` drift entry is also no longer wrapped, so it never ends the attempt this way.
   - The twins in `doc.go`, `state.go`, `strand.go` and `entries_weaver.go` were updated for the need condition; this one was missed.

2. **LOW** — `internal/weaverengine/state.go`, the `StopRecord.DriftAmendments` doc, beside the new `DriftAmendmentsUnread`.
   - It still says the field "counts the parent's drift amendments when a needs-parent stop was recorded".
   - For an unread stop that awaits an amendment, `checkDriftAmended` (`resume.go`) now writes the count read at the first re-entry into it and clears the flag, so the field then holds a later count.

Throwaway repositories: none.

Tool calls:
- Grep for drift-amend and drift-gate mentions outside the edited files: sibling docs, stencils and recipes were not in context.
- Grep for `StopRecord` consumers, plus `doc.go` lines 36–100: only parts of `doc.go` were in context in changed form, and no consumer search had been run.
- Grep for `exactly once` and `NEEDS_PARENT` (F1's set): the other sites had not been searched since the edit.
- Diff of test assertions from the merge base (F7's set): the branch's other added assertions were not in context.
- `verify.go` lines 56–70: the `DriftGate` field doc had only appeared as single grep lines.
