---
round: 3
focus:
  - "Ruling arbiter-r1-6f8c54 (choice b) in the decision record: where orchReleases answers true for the triage agent's listing, does settleTriageAgent in internal/dobbyengine/triageagent.go send its [dobby triage-agent] line to the orch at once, never batched, naming each task the agent made with its waits and asking the release in the same step; and where it answers false, is the current settle and draft offer kept?"
  - "Same ruling: does an escalated agent's hand-on (triageHandOnLine in internal/dobbyengine/triageagent.go) ask the release, with waits, for the tasks the agent already made as well as for those the orch is to make?"
  - "Waits for the agent's notes: the notes the agent promotes are no longer of kind note at settle, so are their waits taken at startTriageAgent over the older listed notes and kept on TriageAgentState, and do the settle and hand-on lines stay correct for a note that became no task, stayed a draft or was folded into a bundle, and for a waited task released since?"
  - "Do contracts/stencils/beam/beam-template-triage-agent.md step 5, contracts/orchrole/role-triage.md (the sentence on the agent's drafts), contracts/stencils/autonomy/autonomy-kind-triage.md, the dobbyengine doc.go triage paragraph and the triage-agent design decision in _lym/landing/summary.md agree with what the code does under that ruling, with the agent itself still setting no depends_on and releasing nothing?"
  - "Does the existing TestTriageAgent in internal/dobbyengine/triageagent_test.go assert the settled agent's line in both cases, release asked and draft offer kept?"
---

The questions cover the ruled change to the triage agent's path.
