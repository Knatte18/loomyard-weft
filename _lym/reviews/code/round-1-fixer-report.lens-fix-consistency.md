```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F8 change set for agreement with its siblings and twins.

**Findings**

1. LOW — `_lym/landing/summary.md`, the "ranks five savings" bullet.
   - The fix reordered the savings by the new rank in report section 8, where the fork-miss fix is third and the darn writer is fourth.
   - The summary still lists Haiku, the reviewers, then the darn writer (8.1%), and mentions the fork-miss fix (10.1%) afterwards with "ranks third".
   - A reader sees the 8.1% item listed before the 10.1% item that outranks it.
   - Evidence: the report's rank 3 row is $563 / 10.1% and rank 4 is $451 / 8.1%.
   - Fix by listing the fork-miss fix in third place.

Everything else I cross-checked agrees:
- The fork-miss figures ($562.78, 10.1%) match across the report lede, the section 5 table and total, the section 8 rank 3 row, and the summary.
- The re-write total ($182.32, 3.3%) and the "about $151" idle-gap figure match across the report table and the summary.
- The compaction counts (56 in hub orchs, 24 and 26 for the two orch sessions) agree across the report's prose and tables.
- The section 8 closing text ("Change 3 is the one with no quality cost", "Changes 1, 2 and 4") matches the new ranking.
- The Method line, the section 5 provenance sentence and the summary's "produces its tables" are consistent.

I made no further tool calls and created no throwaway repositories.
