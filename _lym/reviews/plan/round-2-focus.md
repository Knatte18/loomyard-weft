---
round: 2
focus:
  - "Line budgets: for every card that `_lym/plan/00-overview.md`'s aggregate-goal decision in `## Shared Decisions` names as a cutting card, is its line budget stated in the card and reachable against the current sizes of its test files, given the tests it keeps?"
  - "Report-driven deletion cards: which exports of the packages they cut do other packages' tests call, for instance through `plankit` or `shedfake`, and does each card's keep list cover them?"
  - "Read whole every loomrecipe, loomengine and planparser test file that a card deletes, empties or narrows. Does the card place every test, subtest, accepted-input (check stays silent) case and helper, or drop it with a reason?"
  - "Every other card that folds tests into a table or a flow, in loomcli, planglyph and burlerengine included: does each subtest and each helper used outside its own file have a home that compiles and can still reach the member it tests?"
  - "Cards that turn parallel tests into one serial flow or table: what does the change do to the package's tier1 time, against the decision record's bound that no flow raises a package's cost baseline?"
---

The entries cover what the first review reported as not checked, and the two patterns its findings show.
