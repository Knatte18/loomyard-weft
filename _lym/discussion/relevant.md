# Relevant files

- `internal/shedarbiter/call.go` `Call.settleFresh`, `Call.settleExisting`, `Call.attachAndConclude` — writes the attempt record before the prompt render; D2 reorders it
- `internal/shedarbiter/prompt.go` `Prompt` — renders the arbiter prompt and wraps stencilstore's read error
- `internal/stencilstore/skew.go` `NewerBoardCopyError`, `refuseNewerBoardCopy` — the refusal D3 hands over on
- `internal/sheddriver/drive.go` `goDriver.arbitrate`, `goDriver.handOver` — hands back on an arbiter error today; the hand-over D3 reuses
- `internal/sheddriver/driverules.go` `binaryEligible` — why an awaiting escalation never handed over to the new build
- `internal/sheddriver/stopidentity.go` `classOf`, `recordHalt` — stop classes and the settle stamp the chase reads
- `internal/stopclass/stopclass.go` `Settle`, `ClassStaleBuild` — the settlement table the stamps come from
- `internal/reportengine/timing.go` `PhaseMedian`, `TimingRun` — phase medians over landed runs for D8's bound
- `internal/boardengine/taskguard.go` `checkTaskCreation` — the task guard D15 extends
- `contracts/orchrole/role-autonomy.md` — the orch's autonomy rules D14 changes
- `contracts/orchrole/role-intake.md` — the intake fork rules D10 moves into the intake stencil
- `internal/hubissues/hubissues.go` — the issue listing the dobby reuses; gains the author for D13
- `pattern/PATTERN-daemon-wakeups.md` — the dobby loop's wake rule the new checks stay inside
