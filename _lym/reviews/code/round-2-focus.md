---
round: 2
focus:
  - "internal/areacli/guard.go and internal/configcli/hubwide.go: with an area hub, can any form of `lym config area` run from a host shell write the Bolt checkout or run git commit or push there? Settle whether the diff hardens that path or leaves it open."
  - "internal/areacli/area_test.go, the subtest for a beam start from a host shell over an area hub: would it fail if `BeamStartFromHost` answered ran=false and the start ran on the host?"
  - "internal/areacli/beamstart.go and internal/areaengine/supervisor.go: for two beam starts in one worktree, does each host relay its own run's envelope, and does the call's deadline cover the supervisor's longest wait?"
---

Each entry restates the site and the question to settle; none caps severity.
