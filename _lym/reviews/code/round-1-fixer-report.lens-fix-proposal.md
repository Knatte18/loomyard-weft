```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged each proposal carried out as written (F1–F5, F7–F9, F11) and the F6 change that grew out of one.

1. MEDIUM. The new F6 line in `contracts/stencils/autonomy/autonomy-kind-triage.md`, "A note that needs a project or profile `wide` gets it: make the project with `lym board upsert` and `"kind":"project"`, or set profile `wide`, and report it to the operator."
   - **What breaks:** The triage role file the orch works under still forbids both actions with no level attached, so the orch now gets two conflicting rules for one triage line.
   - **Evidence:** `contracts/orchrole/role-triage.md:60` says "Never make a project or a raddle split from a triage line, never set profile `wide`," and line 62 defers to "the module's instruction" only for motif tasks.
   - **Caveat:** The review's own F6 proposal had the same gap; the fix carried it in.
   - **What would close it:** Level that rule: at `off` and `halts` it holds; at `full` the module's instruction rules.

2. LOW. The F1 capacity row, which is now `halts: VerdictOrch` with `reports: true`, rendered in the overview as `| ... beam.max_runs or beam.gate_host | operator | orch, reports | orch, reports |`.
   - **What breaks:** Every row marks reporting the same way at all levels, so this becomes the only `halts` cell that reads `orch, reports`. That contradicts the review's settled focus point that "no `halts` cell gains the mark".
   - **Overlap left:** The same keys still get different cells from two rows, at both `halts` and `full`. The `set any other per-worktree config key` row reads plain `orch`; the capacity row reads `orch, reports`. So the F1 overlap is narrowed, not closed.
   - **Evidence:** `rowNames.cell` in `internal/stopclass/actions.go` returns `reportsCell` for any orch verdict when `row.reports` is true. The `set any other per-worktree config key` row has `reports` false.

3. LOW. The F5 line in `contracts/orchrole/orch-role.md`, "then resume each as the autonomy table's resume row gives you and report it."
   - **What breaks:** At `full` the resume row reads plain `orch`, not `orch, reports`, so "and report it" adds a duty the row it cites does not give.
   - **Evidence:** In `actions.go`, the `ActionResume` row has `full: VerdictOrch` with no `reports`, and the overview row reads `| resume a halted run, rule a circling stop, run a goto | operator | orch | orch |`.
   - **What would close it:** Drop "and report it", or keep it and say it is on purpose for adopt.

No problems found in F2, F3, F4, F7, F8, F9 or F11.

Throwaway repositories created: none.

Tool calls beyond my context:
- A grep for prose stating the profile-or-project rule, to check whether the F2 split leaves another statement stale. My context did not hold the role and skill files.
- A grep of the role files for profile rules and the `orch, reports` duty, to test the F5 and F6 wording against them.
- A read of `role-triage.md:52-66`, to confirm the rule that contradicts the F6 line.
