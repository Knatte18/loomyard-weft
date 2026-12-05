---
round: 1
focus:
  - "D4 and D5: the one-write create rests on how `lym board merge`, `upsert` and `set_status` combine in one write and how the guard sees that net change; settle whether the record states the observed behavior and where it is pinned, or leaves it for Plan to find out."
  - "D5 and D1 bounds: for each escape the guard opens (the `checkTaskCreation` named pass, the release of a created task, the project taken from a removed note, the skip write), settle whether the Decision states what it can let through and what bounds it, and whether a stale or missing triage record, a restarted dobby or a note the orch took first slips past."
  - "D2 and the Scope's Config line: settle whether `beam.triage_agent` and `beam.triage_agent_timeout_min` are worktree-wide keys a task session may write, and whether any Decision hands the run a hub-wide config write."
  - "Auto-mode assumptions: the claim that the 100k launch cap was set for Haiku workers rests on a fact the record does not cite; settle whether it is pinned or leaves a fact for later."
  - "Acceptance criteria: settle whether each Decision's check names its figure, doc statement or test intent and tier, and whether the stopclass, hubevents and config tests ask for narrow per-case tests one broad test could hold."
  - "Open risks and Goal: settle whether the `depends_on` question for the parent is a real `decision` or one the writer can settle, and whether any Decision edits the task's own board entry or files a task."
---

Seed focus only; each entry names where to look and the question to settle, not a verdict.
