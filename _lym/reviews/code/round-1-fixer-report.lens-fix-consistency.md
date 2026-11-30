```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix's change set against its surroundings.

**LOW:** `_lym/landing/summary.md`, `## Cause`, the two new closing sentences.
- **Summary:** they say the same thing twice, and the second still presupposes the kill that F4 hedged.
- **Evidence:** "The run that left the processes could not be identified from what the report kept." is followed by "Which earlier run was killed is not recorded anywhere the report kept." The review's F4 asked to keep the second sentence, but the added first one repeats it. One sentence is enough, such as "Which run left the processes, or whether it was killed, is not recorded in what the report kept."

I found no other disagreement. The package doc, the `afterRun`, `leftover` and `leftovers` comments, `PATTERN-test-isolation`, the new finding text and its test constant, and the description's Change and Tests sections agree on the descendant rule. The search found no other copy of the old finding message.

Outside this fix's text: `PATTERN-test-isolation` still says the scan "waits up to two seconds for such a process to exit on its own" without excluding an earlier run's process, which the code does not wait for. That dates from the change under review, not from this fix.

Tool calls:
1. `grep` across Go, Markdown and YAML files for the old and new rule wording and the finding message, because my context held only the `internal/testkit` and test-isolation hits.
