---
round: 1
focus:
  - "Front-loading behaviour: in the forecast and admission path of internal/shuttleengine/claudeengine, does a 1h default horizon deliver what the board entry asks (a fresh five-hour window takes sessions as fast as its limit allows), given the target, open reservations, the fallback cap and the end of the window? Do the texts describing it claim more or less than the code does?"
  - "Other readers of the horizon: trace every use of the horizon setting, including the window_room pick factor against weekly_spend and the seven-day forecast used for ordering. What does the shorter default change in the account pick, and do the change description's claims about those effects hold against the current code, with figures where the rubric asks for them?"
  - "Stale statements and figures: search docs, doc comments, template.yaml and tests for worked examples, constants or prose that assumed a 5h horizon, including pick-score examples in docs/reference/claude-accounts.md, and check that each new figure matches what the code computes."
  - "Changed tests in forecast_test.go: for each existing case whose inputs or expected values moved (reservation counted and lapsed, seven-day admit and over-target cases), does it still check what its name and the test's doc comment state, and does the loosened-check rule apply?"
  - "Merge danger: check the door and blast radius in _lym/landing/summary.md against a changed shipped default, including how it reaches hubs with or without an explicit horizon setting and which modules consume the admission and pick results."
  - "Scope against the board entry: compare each thing the entry's Idea asks for with the diff and the change description, including the step about the stopgap keys, and judge any omission by the rubric's decision-record-alone bullets."
---

Seed focus for a one-commit range that changes the shipped `claude.pacing.horizon` default, with its docs and tests.
The answer key is the decision record alone, whose only filled section is `## Goal`.
