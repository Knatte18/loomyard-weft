---
round: 1
focus:
  - "Deleted rows in the flow and verdict tables (mergeflow_test.go, merge_test.go, handover_test.go, parenttips_test.go, removal_test.go, teardownchild_test.go, teardownjob_test.go, pull_test.go, boltpull_test.go, takeover_test.go, anchor_test.go): for each removed outcome, does a kept row or kept test still guard it against the D2 risks, including the fifth one (a record or run state written wrong) that the later ruling in the record adds? Judge by the code each row exercised, not by the row's name."
  - "Refusals: for every deleted test or row that drove a refusal, is there a kept test driving the same refusal through the same verb? Where a fake lost a field, check every test that used to set it."
  - "Merged flow-and-verdict tables and trimmed fakes: does each kept row still assert what its name says, including the read-before-lock, tag-before-delete, probe-before-removal and record-before-merge orderings where the order is the guard? Did any assertion get weaker when two tables became one?"
  - "Removed tests and whole rows that left a production rule with no test at any tier (see the removed-test and no-unit-test lists in _lym/landing/summary.md): does any of these rules guard one of the D2 risks, or fall under D7's one-table-per-unreached-rule list? Does a production function now lack any caller but a deleted test?"
  - "Change description against the diff: check the claimed replacements in other packages' tests actually reach the named rule, the list of narrow tests that stay covers every narrow test left outside D7's kept list with its risk or D2 bullet, and the before/after figures match D12's way of measuring."
  - "Stale mentions: do any docs, pattern backgrounds, guard lists or comments still name a test, subtest or helper that the diff deleted or renamed?"
---

Seed focus for round 1. The diff is test-only apart from one comment, so the main risk is coverage lost through a deleted row or assertion.
