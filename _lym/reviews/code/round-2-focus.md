---
round: 2
focus:
  - "Every board opened with the caller's strand name (`internal/boardcli` PersistentPreRunE and `internal/retrocli/cli.go` openBoard): does each wire the intake guard's listing reader so an intake strand cannot file or release a task through either verb?"
  - "`internal/intakeagent/agent_test.go` and `internal/boardcli/intakestrand_test.go`: do the tests stand in for shuttleengine or reed with a hand-written fake of an interface, or drive a real runner over the shuttle kit?"
  - "`internal/boardengine/intakeguard_test.go` TestIntakeStrandGuard and `internal/boardengine/replay_test.go` TestFabricReplay: would a break in the type-label check on a note, or in the add branch that carries the outsider mark onto origin's entry, fail a test?"
---

Focus targets the gating findings of round 1 and their fixes.
