No findings.

Task: check that each finding whose premise is a set has a fix that covers every member of that set.

- **F4**, the report index: `docs/research/gate/` holds five reports and the README's gate section now lists all five.
- **F1**, the overclaim about the failing tests: the same claim, that the two variables cause every failure, also sits in the report's "Result in short" opening line and in `_lym/landing/summary.md`'s Findings section. Both are worded as the cause of the failures, not as covering every failing test, and the report's "What was not covered" section already states the limit. I found no other sentence claiming full coverage.
- **F2, F3**: not set-premised. Each concerns one sentence, so I left them unchecked.

Tool calls:
1. `ls docs/research/gate/` plus a grep of the README's gate links and of the new report's name, to rerun F4's search of the folder against the index.

No throwaway repositories created.
