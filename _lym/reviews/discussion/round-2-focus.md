---
round: 2
exclude_lenses: []
focus:
  - "In _lym/discussion/decision-record.md, check how the record tells a halt that needs settling from a wait by design. `handBackRun` in internal/sheddriver/drivehandback.go parks the run after a hand-back, and an awaiting stop that is no review escalation gets an empty class from `classOf` and no halt facts from `recordHalt`. Does the halt trigger fire on every unsettled halt and on no planned wait?"
  - "In the same record, check which running rows wait by design with idle agents and no park, such as a pawl run at Beam-Await, a raddle run waiting for the operator's split approval, PR-Review and Sampler-Session. Does any quiet-run or long-row stall chase one of them?"
  - "In the same record, check the one-chase precedence between stall kinds: can it keep a stall that may be posted as severe from ever being chased or posted, and does its memory of chased keys outlast the stall that set it, given that severeRun in the severe-stall code rebuilds stall memory from current readings each tick?"
  - "In the same record, check the clock and bounds of each new stall kind: which of wall-clock or awake time its chase and severe intervals use across machine sleep, what its time bound is computed from, and whether a driver that dies between starting an arbiter and recording it can be chased while that arbiter or a respawned driver is still working."
  - "In the same record, trace outsider-written GitHub text to a started task. Bug-note triage trusts a note by author, the intake rules import issue comments into entry bodies and split comments into notes, and internal hubissues records no comment author. Can any outsider text reach a promoted task, and can triage promote a note under a beam whose beam.autonomy is not full?"
  - "In the same record, check what the spawned intake agent can do with outsider text in front of it (closing issues, board upserts, merge, mail) and which code bounds each, and whether the new role names its parent, renders the parent and edit directives, and matches across engines as PATTERN-stencil-ownership and PATTERN-engine-parity require."
  - "In the same record, walk the intake run end to end: where the verb may run (machine and orch), what starts an agent on a listing, when the agent counts as finished, what is reported after a partial or failed run, and whether a bug note can be lost before the orch reads of it."
---

No lens is excluded: each lens run this round has findings at MEDIUM or worse.
