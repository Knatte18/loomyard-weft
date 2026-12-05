```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward: one LOW finding.

- **LOW — a refusal the fix added has no way forward of its own.**
  - **Changed text:** the decision record's acceptance criterion for `internal/boardengine` now lists "a create write in a live project that names no status" under "refused with a way forward". Line 90 of D4 also says a create write that names no status "reads as a release, so the board refuses it for a task in a live project".
  - **What is wrong:** D5 never names the way forward for this refusal. Its only text is "The guard then refuses the write if the task it releases sits in a live project". The catch-all way forward "naming the two writes" does not say to repeat the write with status `""`. A test writer has nothing to assert for this row. The agent, which D4 sends to escalate when "a write it needs is refused", wakes the orch for a mistake it could fix itself.
  - **Evidence:** D5's create-write bullet (decision-record.md:141) and its "Every other change is refused with a way forward naming the two writes" (decision-record.md:145). D4's escalation rule (decision-record.md:111) and its two self-settled refusals (decision-record.md:112-114), which do not include this one. The constraint that each guard refusal names its way forward (`PATTERN-refusal-way-forward`).
  - **Change that would close it:** in D5, give the live-project release refusal the way forward "name status `""` to leave the task draft".

The other ways forward the fix added hold:
- **`depends_on` refused:** the refusal is reachable through the merge's upsert, and D5 already gives it a way forward.
- **Pass row with status `""`:** this can be built. No validator in `internal/boardengine` refuses status `""` on an upsert.
- **Skip cleared during the flight:** the row can be reached, because the held set is cleared when the notes enter the seen set.
- **Settle's level:** it can be read from the in-flight state the start writes.

Throwaway repositories created: none.

Tool calls:
- grep of `internal/boardengine` for status validation: my context did not show whether an upsert accepts status `""`.
- grep of `internal/boardengine` for writers of the `"status"` key: same reason, to find any status validator or guard field diff.
