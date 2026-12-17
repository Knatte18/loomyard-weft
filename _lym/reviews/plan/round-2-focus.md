---
round: 2
focus:
  - "Cards 8, 12 and 16 (`_lym/plan/08-farmwire-move.md`, `_lym/plan/16-farm-packages-move.md`): for every test file that moves into `lymnet` or calls a retyped function, such as those under `internal/farmserve` and `internal/farmlisten`, does each lym package use and each changed signature have a counterpart at the gate of the card that breaks it? Read the files whole, not only production callers."
  - "Card 9 (`_lym/plan/09-link-channels.md`): which side, the listener's own control handling or the farm's `ProvisionChannel`, handles each frame type, `FrameProvisionState` for a pushed release included, and does that agree with the overview's `channels-by-name` decision when a listener is wired with no farm channel?"
  - "Cards 11 and 18 (`_lym/plan/11-farm-starter.md`, `_lym/plan/18-sshd-container.md`): does the forced-command script start a mode that `ServeRole` knows, given that it selects farm modes by the command line and helper roles by `RoleEnv`? Trace each assertion of card 18's flow test, through `forward` and what `peerengine` writes (`lymnet/peerengine/setup.go`), and settle which the container as described can reach."
  - "Cards 10, 11 and 15: what exactly makes the stand-in starter refuse a job's guards, and do the kept tier1 tests that set `PipeWaitDelay` (`runner_integration_linux_test.go`, `runsession_integration_linux_test.go`, `socket_integration_linux_test.go`) still pass under that rule?"
  - "Cards 12 and 13: read card 12's tier0 and contract tests row by row against the narrower setup on the stand-in. Which checks does the narrower setup change?"
  - "Card 17: run the repository search its repository-wide claim rests on, or one of your own if it names none. Does it find any instance outside the card's targets?"
---

The last three entries, and the flow-test half of the third, cover ground not yet checked in full.
