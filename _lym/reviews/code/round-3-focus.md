---
round: 3
focus:
  - "internal/areacli/guard.go exemptInvocations and internal/configcli/hubwide.go newHubCommit: settle whether `lym config area` run from a host shell over an area hub can still reach CommitWritten or Push in the Bolt checkout, whose git directory agents inside the area write."
  - "internal/areaengine/supervisor.go beamStart and internal/areaengine/file.go BeamStartOutput: settle whether a second beam start in one worktree, begun after the first run ends and before its host reads the output, can truncate or replace the file the first host relays."
---

Both entries name the two findings still open after round 2.
