---
round: 3
focus:
  - "Which filers' notes wait: ruling arbiter-r1-06091a chose option (b), so under immediate only a filer task whose run profile is driver sets FiledByRun and FilerInFlight, and an ordinary run's note goes to triage at once. Does internal/beamcli/dobbytriage.go (filingRunsInFlight and triageNotes) do that?"
  - "Where the run profile comes from: how does the dobby resolve a filer's profile when the board entry's profile (boardengine.Task.Profile) is empty and the recipe default applies, and what do the filer's notes do when that profile cannot be read? Is the wiring into the dobby's triage deps complete?"
  - "Do the tests in internal/beamcli/dobbyintake_integration_test.go pin both a driver filer whose note waits and a non-driver in-flight filer whose note carries neither FiledByRun nor FilerInFlight?"
  - "Text agreement with the driver-only wait: do docs/overview.md (the beam.triage_* section and the board-stamp paragraph), README.md (the triage settings paragraph), contracts/orchrole/role-triage.md, internal/dobbyengine/doc.go, internal/dobbyengine/triage.go, internal/dobbyengine/template.yaml, internal/beamsetting/beamsetting.go, triageFilerWaitMeaning in internal/dobbyengine/reinterpret.go, the doc comments in internal/beamcli/dobbytriage.go and the change description all say which runs' notes wait, as the code does?"
---
The one point left open is which runs' notes wait under `immediate`. The entries above cover the behaviour, how the profile is read, the tests and the texts that describe it.
