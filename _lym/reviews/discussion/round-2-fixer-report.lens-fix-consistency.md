```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changes to the decision record and support log still agree with every sibling row, decision, criterion and cross-reference they touch.

**MEDIUM: D3's rationale still says the table only restates today's rules, but the new motif-task row changes what `full` allows.**
- Changed text: the new D3 row "make and release a motif task from a note that needs a Discussion | operator | operator | orch".
- Sibling left as it was: D3's Rationale, which still reads "The verdicts are today's role text and Go branches made explicit; what a level allows changes only by the triage cadence of D6 to D9 and by the bound above on the orch's writes of beam.autonomy and the triage keys."
- Evidence that this is a change: the deleted Open risks bullet said D3 keeps a note that needs a Discussion "the operator's at `full`, as today".
- So the new `orch` cell at `full` is a third change to what a level allows, and the rationale doesn't name it.
- The new profile-and-project row is a similar case. It holds the orch back from a write the old "set any other per-worktree config key or `run_settings` key" row allowed. The phrase "the bound above" may cover it, but only loosely.
- Fix: add the motif-task change at `full` to the rationale's "changes only by" list.

**LOW: the D4 criterion doesn't cover the new unreadable-input case.**
- Changed text: the widened D3 row "accept a review round over an open BLOCKING finding, a red gate or an input that could not be read | operator | orch | held".
- Sibling left as it was: the D4 criterion, which checks the `full` refusal only "over an open BLOCKING finding" and the unread-level refusal only "over an open BLOCKING finding or a red gate".
- Nothing checks the unreadable-input case the row now names.
- The criterion isn't wrong, only narrower than the row it tests.

Tool calls: none; everything this lens needed was already in context.
