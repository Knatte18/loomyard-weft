```yaml
lens: fix-consistency
outcome: reported
```

Task: the fix-consistency check of the round-1 change set to `decision-record.md` and `support-log.md`.

**1. LOW: the D7 review criterion misses the new class 2 change.**
- Changed text: D7's new sentence, "Severe halts' class 2 sentence in `role-autonomy.md`, \"you file none beyond a merge task\", names the Full autonomy triage exception beside the merge task."
- What is wrong: the D7 acceptance criterion was not updated. It still reads only "`contracts/orchrole/role-autonomy.md`'s Full autonomy holds the triage rule as D7 states it, and asks for a why…"
- Evidence: the class 2 sentence sits under `## Severe halts` (`contracts/orchrole/role-autonomy.md:37`), not under `## Full autonomy`. No review criterion checks the new change.

**2. LOW: two new auto-picks are missing from the Question ledger.**
- Changed text: D8's "waiting at most 5 seconds", and D6's triage stamp with the held set it fills when autonomy returns to `full`.
- What is wrong: both are new defaults or placement rules in D6 and D8, but the Question ledger has no entry for either.
- Evidence: the record's Auto-mode assumptions say "Every default, placement and release rule in D3, D6, D7 and D8 is an auto-pick; the support log's Question ledger records each with its reason." Q7 still describes only the first-run hold, and nothing records the 5-second wait.

**3. LOW: the D12 glossary does not name the sender restriction.**
- Changed text: D7's first bullet and its Bound, which now restrict triage to a line from `&lt;shortname&gt;:DOBBY`.
- What is wrong: the D12 `task` glossary line was left as it was. It still says "the orch under full autonomy from bug notes a `[dobby triage]` line lists", without the sender restriction D7 now has. The D7 bound was changed but this twin was not.
- Evidence: D12's `task` line in `decision-record.md`, compared with D7's Bound.

I made no further tool calls and created no throwaway repositories.
