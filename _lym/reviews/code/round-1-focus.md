---
round: 1
focus:
  - "Deleted tests against D6 and the plan's 'Deletion by report' decision (cut commits for cards 9, 14, 20): for each deleted test, does the named row or flow assert the same outcome over a case that reaches the same branch, and does every covering test relied on still exist? Look hardest where the justification is only the redundancy report's coverage listing, including the Loosened-Check lines."
  - "Deleted tests justified as wording pins, a lower package's own answer, a past finding or 'guards nothing critical': does any of them guard something D6 calls critical (wrong code landing, data loss, a corrupted record or run state) with no kept assertion that fails on its break?"
  - "Deletions and folds outside the cut commits (cards 1 to 8, 10 to 13, 15 to 19, including test files that lost lines to a rig or table card): is every removed assertion accounted for in the change description and still held somewhere?"
  - "Completeness of the change description against D6 and D7: compare the set of top-level tests removed by the diff with the per-package lists, and check the stated figures and their evidence against what D7 asks for, including whether the after figures describe the tree at HEAD and whether the tier and test counts are named consistently."
  - "Moved rules (gaterules.go, turnendrule.go, limitrule.go, the two slicerule.go files, sandboxanswer.go and their callers): is behaviour unchanged, including evaluation order, lazy versus eager reads and effects, counter updates and the time value used? Do the D3 and D2 constraints on return values, fact structs and row cases hold?"
  - "D2 and D5 tables and flows: do the rule rows hold the cases the deleted tests asserted, and do the root flows drive only exported calls and assert outcomes, records or rig-recorded reed calls rather than unexported state?"
  - "The tier1 hook tables in claudeengine and codexengine and the sandbox exec test: is each hook or guard kind and each shell-side branch of the replaced tests still a row, under the same shell, asserting as much as before?"
  - "D4 rigs: does any fake engine, fake reed or pane wrapper type remain outside the rig files, does the diff add a new kind of stand-in, and do the capability hiders still leave each missing-capability branch reached by a test?"
  - "D8: does any comment, doc.go, pattern/*.md background or shuttle-reed.md row still name a removed test, helper, fake type or fixture, and do names D6 requires to be kept survive?"
---

Seed for round 1, drawn from the decision record, the plan overview and the commit messages.
The diff itself has not been reviewed.
