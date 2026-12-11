```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fixer's change set against its surroundings and against every member of each finding's set (lens fix-code-consistency).

**Sets I left unchecked:** none. I reran the searches for F1, F2, F3, F4, F5, F6, F7, F8 and F11. F9 and F10 have single sites, which I checked in my context.

**Findings**

1. **MEDIUM**: the F6 change, `contracts/stencils/autonomy/autonomy-kind-triage.md:6-7` ("A note that needs a project or profile `wide` gets it: make the project with `lym board upsert` and `"kind":"project"`, or set profile `wide`, and report it to the operator."). The new stencil text contradicts the orch's triage role file, which applies to the same triage lines at `full` and was left as it was.
   Evidence:
   - `contracts/orchrole/role-triage.md:12-13` says "At `full` the autonomy table's triage row has you make the tasks yourself, by the rules below".
   - The same file's "What stays a note" section, at `contracts/orchrole/role-triage.md:59-61`, says "A note whose work needs more than darn `light` or `solid`, such as a feature, a scope change or a wide change, stays a note." It also says "Never make a project or a raddle split from a triage line, never set profile `wide`".
   - That file overrides only for motif tasks: "Make a motif task only when the module's instruction says so".
   - So at `full` the orch gets opposite rules on making a project or setting `wide` from a triage line.
   - The twin sentences in `role-triage.md` need the same levelling.

No other findings:
- F3: the remaining "on the operator's word" sites either concern a pull request's review or the landing, or already name `off` and `halts`. Examples are `orch-role.md:101` and `role-beams.md:90`.
- F7: the other "only the operator decides what becomes a task" sites are the refusals and stencils addressed to a run's agents (`taskguard.go:48`, `intakeguard.go:178`, the loom and darn stencils). The orch is exempt from those, so they are not stale.
- F1 and F2: nothing else names "a gate tier's farm", "a tier's farm" or "or a triage key".
- F4: no other doc says `lym beam autonomy` runs from a task worktree.
- F5: no other copy of the narrowed adopt sentence exists.
- F11: the other mentions of `lym adopt` (`orch-role.md:241`, the board skill at line 232) do not restate the table row.

I created no throwaway repository.

Tool calls:
- One grep reran the set searches for F3, F7, F1/F2, F5 and F6 across the repository, which my context did not hold.
- One read of `role-triage.md:50-70`, plus greps for the F2, F4 and F11 sets. The F6 search had turned up that file and the sets were not in my context.
- One read of `role-triage.md:1-20`, to confirm the file applies at `full`. My context lacked its header.
