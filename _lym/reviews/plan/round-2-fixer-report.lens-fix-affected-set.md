```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F21's and F22's own searches over the plan cards and check the fix covers every member. Results are below.

**F21 (`DriverGUID` / driver-by-reed.json set)**
- The search over all plan cards finds no remaining `DriverGUID`, `DriverRow` or `Directory` mention.
- Every site that named the GUID is covered: card 6's `Worktree`, its `Decide` rule, its `TestDecide` row, card 7's `facts` clause and step 2, and the overview's "Relaunch targets".
- No findings.

**F22 (kinds that start or wake a driver without the verbs' refusals)**
- The only `refuseRestart` call sites in code are `start.go:551`, `start.go:641` and `resume.go:350`.
- Card 8 now covers `loom-driver` and `loom-resume`, the two kinds that start or wake a driver. `loom-step`, `loom-arbiter`, `webster`, `replay` and `account` have no `refuseRestart` call in their verbs, so none is missing.
- `start.go:641` is a second per-attempt check inside the start loop. Card 8 does not mention it, and the review did not ask for it, so I am not raising it.
- The finding below stands.

**[LOW] Card 8's `Uses` list is stale after the F22 edit**
- Changed text: `08-loom-broker-runner.md` Intent lines 65–75 (the new `refuseRestart` and `LoomBootstrapLock` steps) against its `Uses` list (lines 17–38).
- The Intent now relies on `internal/loomcli#loomCLI.refuseRestart`, `internal/loomcli#retryStart` and `internal/loomengine#LoomBootstrapLock`.
- `Uses` names none of them. It lists only `retryResume` and `refuseOverUnfinishedMerge`, so the card's declared dependencies disagree with its text.
- Card 7 shows the convention: it lists `internal/loomengine#IsDriverStrand` under `Uses` for the function it relies on.

Throwaway repositories created: none.

Tool calls:
1. Grep over all plan cards for the F21 terms: the fix's changed text is in my context, but the cards' other mentions were not.
2. Grep over all plan cards and `internal/loomcli/*.go` for `refuseRestart` and the lock names: needed to enumerate the call sites and card 8's `Uses` list.
