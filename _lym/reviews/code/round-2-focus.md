---
round: 2
focus:
  - "internal/dobbyengine/triage.go#orchReleases and internal/beamcli/dobbytriage.go triageNotes: a bundle of fixes moves into the project board.bundled_fixes_project names (contracts/orchrole/role-triage.md, lines 52-53), whose run_settings can set its own beam.autonomy, and the draft offer reads the level of the task it made (internal/autonomyengine/release.go, offered). Does a triage line ever ask the orch to release a task the offer would leave to the operator?"
  - "contracts/orchrole/role-triage.md (bullet at line 54) and contracts/stencils/autonomy/autonomy-kind-triage.md (line 10): the draft offer (planOffers) releases a task in an ordinary project only with its whole project, never while the project holds a status or park. Does the same-step release keep that rule for a task that stays in its note's project?"
  - "contracts/orchrole/role-triage.md (line 56) and contracts/stencils/autonomy/autonomy-kind-triage.md (line 11): the line's waits are read when the line is written. Does the depends_on the orch sets stay right when it has released another task on the same module since, when an older note of the line becomes no task, and when an older note is folded into a bundle?"
  - "internal/beamcli/dobbytriage.go around line 90: can ModuleWaits name a task from which the note's slug is already reachable over depends_on and project membership, so that the orch's set-deps is refused as a cycle?"
  - "internal/beamcli/dobbytriage.go around line 34: when the board config fails to load in the Notes closure, which triage and hand-on paths fail, and does the logged error name the cause?"
  - "internal/dobbyengine/intake_test.go around line 688: would the tests fail if orchReleases answered true when any note of a line reads orch, instead of requiring every note?"
---
