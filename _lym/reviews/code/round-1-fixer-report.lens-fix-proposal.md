```yaml
lens: fix-proposal
outcome: reported
```

**No findings.**

- **F1:**
  - The pinned branch in `moveLine` is only reached when `choice.Machine != current.machine` and `current != nil`. Under `Pinned == MachineFarm` with `farmUp` true, `Farm` is non-nil in `ChooseMachine`, which then forces `Machine = MachineFarm` (`chooser.go:126-128`). So a pinned move to the farm happens only when the wait was local, and the farm was down and has come back. The line's "up again" is true.
  - A pinned move to this machine cannot happen while the farm is up. When the farm is down, the earlier `!farmUp` branch prints the line, so the new branch never shadows it.
  - `moveLine` has the one call site, which was updated (`farmchoice.go:110`).
- **F2:** the two doc sentences match `ChooseMachine`'s own doc at `chooser.go:95-96`, including the exception for a farm pin with no farm candidate. The text names no tooling.

Throwaway repositories created: none.

Tool calls:
1. `grep Pinned` over `internal`: to find every use of the pin; my context had no `chooser.go` or other `Pinned` sites.
2. Read `internal/gateslot/chooser.go` lines 55-140: to check `ChooseMachine`'s pin behaviour; `chooser.go` was not in my context.
