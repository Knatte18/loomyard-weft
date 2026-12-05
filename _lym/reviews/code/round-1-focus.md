---
round: 1
focus:
  - "internal/dobbyengine/triageagent.go, triage.go, loop.go: does a line at `full` start at most one agent, keep `LineOwed` while one is in flight, and fall back to the orch post on a failed start or a missing seam, so no line is lost?"
  - "internal/dobbyengine/triageagent.go conclusion step: do settled, escalate, an unreadable report and the deadline each end as the record says, with the triage record and strand removed and the in-flight state restored on a restarted dobby?"
  - "Seen, held and due-listed sets: do the notes enter or leave them only once the agent settles or the hand-on posts, skipped notes included, and does a failed hand-on post retry without marking notes seen?"
  - "internal/dobbyengine/reportflush.go: is the `lym-settle` delivery judged by `stopclass.Decide(stopclass.ActionOrchWake, ...)` at the line's level kept in the in-flight state, rather than `Report.Level(slug)` or `Triage.Level`, and does a slug-less settle stay in the flush's scope?"
  - "Code-level autonomy: does any new branch on who takes triage ask `stopclass` rather than test the level itself, and do the three `stopclass` rows read none, none, lym with the agent prompt listing only verbs whose row gives them to `lym`?"
  - "internal/boardengine/triageguard.go: does the create write refuse a removed or kept note carrying `outsider_text`, a set `depends_on`, and a release, each with a way forward, per the amended record; is the guard tested by one broad test?"
  - "contracts/stencils/beam/beam-template-triage-agent.md against D4 and the amended record: every task stays draft, no depends_on, no release, the never-list, the escalation cases, the report keys; does it drop or weaken a rule of `role-triage.md`?"
  - "contracts/orchrole/role-autonomy.md, role-triage.md, docs/overview.md and the glossary: does each carry the wording D7 and D8 and the acceptance criteria ask, with no tooling names in repository docs the diff adds?"
  - "Seams and keys: are `beam.triage_agent` and `beam.triage_agent_timeout_min` declared, defaulted in the dobby template, left out of run settings and the landing's config-change notice, wired in beamcli like the piecer's, and the launch free of a context cap?"
  - "Tests in triageagent_test.go and the parity and hubevents tests: do they follow the test-economy rule, avoid tautological expectations, and cover the acceptance list without per-helper or duplicate cases?"
  - "The change description `_lym/landing/summary.md` and the merge-danger door and blast-radius lines against the diff, including the board-guard and state-record format changes."
---

Seeded from the decision record's amended entries, which leave the agent's tasks draft and move `depends_on` and release to the orch.
