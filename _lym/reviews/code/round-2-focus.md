---
round: 2
focus:
  - "internal/dobbyengine/triageagent_test.go (TestTriageAgent): do tests pin that an agent whose line reads taken is never restarted or stopped, even when idle past the grace, and that a taken reading resets the capped restart count?"
  - "internal/shuttleengine, Runner.PromptTaken: does a test drive it over a run record and an events file for an empty prompt line, a matching turn start past the offset, a non-matching one, and an offset past the file's end?"
  - "internal/beamcli/dobbyagents.go (the undelivered-line reading) and internal/dobbyengine/triageagent.go (the restart): what happens to an agent whose line was pasted but never submitted, so its input box holds a draft, and do the field and method doc comments match that behaviour?"
---

The entries cover the test coverage of the restart's two guards and the reading of a held input box.
