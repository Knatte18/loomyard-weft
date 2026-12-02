---
round: 1
focus:
  - "D7, D1 and D4 (decision-record.md): which tool facts about Claude Code do they rest on, such as an idle session's status line not running, the unset CLAUDE_CONFIG_DIR meaning `~/.claude`, and `rate_limits` being the only payload field needed? Does each state the observed result and where it is pinned?"
  - "D1, D2, D4, D9, D13 (decision-record.md): for each escape hatch, skip or bypass (login check skipped by `lym claude login`, a hand-set row pinning over the chain, the legacy letter counting as listed, the seeded registry, `account set` moving an orch), does the Decision state what it lets through and what bounds it?"
  - "D8 and D10 against their acceptance criteria: do the worked figures in the tier0 and tier1 criteria follow from the stated formulas, and do D8's rate definition, D7's sampling and pruning, and D10's reservation lifecycle agree on what counts as active and when a reservation closes?"
  - "D1, D3, D6, D9, D11, D14 (decision-record.md): does each rule that reads a stored record (a row, a per-hub block, a legacy number, a latest pick) say what happens when the record is missing, stale or from an older build, with no two Decisions giving different answers for the same record?"
  - "Open risks and Auto-mode assumptions (decision-record.md): does any line leave a fact for Plan or an implementer to find out, or ask the parent for a call the writer can make? Check the T7 skew line against D1's walk."
  - "Consistency between decision-record.md and support-log.md: does a question-ledger entry or lens-review fix still match the Decision it names (for example Q4's `run_settings` against D1, Q6's averaging window against D8's rate span, Q8 against D8's two-session constant), and does any requirement sit only in support-log.md, which Plan-Write never reads?"
  - "Acceptance criteria: is each figure, doc statement and test named with its measured case, intent and tier, and does the Review list cover every doc statement a Decision changes, such as D7's status line, D15's overview and the PATTERN changes?"
---

Round 1 seed.
The record is long and cross-linked, so the focus goes to tool facts, bounds on new bypasses, internal consistency of the forecast arithmetic and lifecycle, record-migration behaviour, and record-versus-log drift.
Nothing here asks for rejected alternatives, call-site enumeration, per-case tests or a Notes subsection.
