---
round: 3
focus:
  - "Arbiter budget accept in decision-record.md D2 and D10: check what the record says `budget-accept` does at `halts` and at `full` against internal/stopclass/actions.go and internal/arbiterstop/budget.go, and whether a hub at `halts` or `full` is told every change it gets, including a round past its budget with an open BLOCKING finding."
  - "Triage record lifecycle in D8 (internal/dobbyengine/triageagent.go, internal/boardengine/triageguard.go): settle what ends a record past its deadline or one that cannot be concluded, whether the hand-on is mailed once, and whether an ended strand can still write to the board."
  - "Triage lines and `lym board triage start` in D7 and D8 (internal/dobbyengine/triage.go): settle whether the dobby's line and the verb apply one filter to a note titled `Decision for <slug>:` and to a note whose own cell is overridden to `operator`, and what happens to a line with no note left."
  - "Mailbox takeover, release offers and intake in D5, D7 and D8: settle whether the carried offer memory can be compared with what the new verbs print, and whether the module's intake memory gets the failed and waiting issues it needs."
  - "D4's override rule and the orch's steps at `full`: settle whether the rows closed to overrides today stay closed, and whether the orch can reach a research note its own row gives it."
---

Focus targets the still-open design areas. Everything else in the record is settled.
