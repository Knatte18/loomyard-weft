---
round: 1
focus:
  - "internal/boardengine/triageguard.go and its test: at full, does a note whose depends_on names an open entry become a task carrying that wait, while parked notes, triage_skip notes and notes waiting on a note stay notes? Check off and halts behave as before."
  - "internal/dobbyengine/triageagent.go, triage.go and the beam triage-agent stencil: does the triage agent set depends_on (note waits and overlap chains) and release the task itself at full, leaving a feature-labelled task unreleased? Check the same code at off and halts is unchanged."
  - "The triage-agent-darn and release-draft rows (internal/stopclass/actions.go), contracts/orchrole/role-triage.md, the dobby triage line and docs/overview.md: do they all say the same thing as the code, at full and at off and halts?"
  - "The triage mail to the orch: does it report what was made and released and ask nothing of the orch at full, and does the code that builds it agree with the role text?"
  - "internal/dobbyengine/doc.go and doc_tenter.go: the doc move and rewording must lose no content and keep comment conventions."
  - "Tests: do the changed tests in triageguard_test.go and triageagent_test.go still check what they say, and do they cover the feature-label exception and the wait-carried-into-depends_on case?"
---

Seeded from the decision record's Idea section; its Scope, Decisions and Acceptance sections are empty, so the focus follows the Idea's bullets and its closing line that rows, role text and dobby line change together.
