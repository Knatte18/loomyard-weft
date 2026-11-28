---
round: 4
focus:
  - "Card 3 (_lym/plan/03-remove-rule.md), ordering of the removal's local steps: for local mode and outside it, and for each early exit, compare when the refill check, the task-branch delete, the failed-push record clears, dropHeldRecordsRef, the housekeeping and the teardown-child hand-off run with the order in remove.go, including which of them run under the slug's teardown lock and what the mutations record lists. Which planned or kept test fails if that order changes?"
  - "Card 2 (_lym/plan/02-teardown-child-rule.md), the teardown-child rule's skip conditions: for no origin remote on the records store only, on the code store only, an empty records tip, an empty lease tip and a skipped archive, with and without delete_task_on_origin, does each listed or omitted action and recorded skip reason match remoteteardown.go? Do the planned TestTeardownChild rows pin each shape, and do the rule bullets agree with the removal list and with card 3?"
  - "Cards 3 and 7 (_lym/plan/), deleted tests: for each test or table row a card deletes, including the TestArchiveOwnerTips rows for an unpushed code tip, an unpushed records tip and an unreachable origin, and the TestReadOwnerArchives rows for a decoy branch, a records branch and the keep filter, does a named holder assert the same rule, as the decision record and its added entries require?"
---

The first two entries cover the places where the rule's action list was found to depart from today's behavior.
The third covers test holders, which the decision record asks the plan to account for.
