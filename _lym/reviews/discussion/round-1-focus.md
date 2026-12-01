---
round: 1
focus:
  - "D1 table, before figures and targets: check that the measured-at-`0e4f21e36` figures and the stated targets are internally consistent with D6's comment count and D1's rationale, and that each target is a figure the criteria can measure."
  - "D2, D3, D4 attack surface: the shared reader, the runner registry and the two `gitexec` exceptions (`destroy.go`, `housekeeping.go`) each skip or loosen something; check each Decision states what it can now let through and what bounds it."
  - "D4 tool facts: `git rev-list --left-right --count` and the claim that go-git status and ancestry walks are slower rest on stated behaviour; check each carries an observed result and a pin (test, recorded command or doc)."
  - "D7 and the Acceptance criteria: each remaining check names its figure and measured case, doc statement, or test intent and tier, including the lock-interleaving, gate-table and fetch-count tests."
  - "D2 and D1 deferred facts: look for facts the design rests on that Plan or an implementer must still find out, such as the `Reread` semantics, per-verb before figures, or the snapshot fields the core declares."
  - "Decisions against board-entry rules: no Decision edits this task's own board entry or files or promotes a task; D10 and the PATTERN changes edit only pattern files."
  - "Relocation: check whether Auto-mode assumptions, Open risks or the Rationale paragraphs of D1, D4 and D10 carry a requirement the plan writer needs, or only deliberation that belongs in `support-log.md`; extract any requirement into a Decision or Constraint before proposing a move."
---

Round 1 seed. Instances were checked against the `Do not flag` list: the missing rejected alternatives in `decision-record.md` and the absent call-site enumeration are not focus entries.
