```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixer's changes to the decision record agree with the sections around them, and that no edit left its twin elsewhere unchanged.

- **MEDIUM**: the operator's new entry is only half carried into the record body.
  - Changed text: Scope Out, "task `full-triage-agent` builds them", and the D9 triage row, "until task `full-triage-agent` seats it".
  - The fixer took "Building the triage agent itself stays in full-triage-agent" from the entry "Added after Discussion (operator, 2026-12-05): Notes full autonomy skips, and who keeps the overview" and put it into Scope and D9.
  - The rest of that entry has no counterpart in the body: "The board gets a flag on a note that full autonomy skips … An agent that assesses a note may set the flag with its reason".
  - Scope still reads "In: the decisions below, D1 to D9". No decision, Constraint or Acceptance criterion builds or tests the flag.
  - The entry also says "Triage at full covers enhancement and feature notes as well as bugs". The changed D9 row instead seats triage with "the orch, on the `[dobby triage]` line, as today", which leaves the triage note types unaddressed.
  - Plan-Write would find the flag in an added entry with nothing in the body or acceptance criteria, and Scope's "D1 to D9" reads as leaving it out.

Every other sibling and cross-reference agrees with the change:
- the `lym-settle` row and the D1 acceptance count of four;
- D4's any-cause grant and the `--in-scope` Constraint;
- D3's two closing verbs, its hand-on list and its Review bullet;
- D9 and the Constraints, Auto-mode, Open risks and Notes sections.

No throwaway repositories created. No further tool calls made.
