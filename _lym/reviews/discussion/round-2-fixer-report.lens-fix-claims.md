```yaml
lens: fix-claims
outcome: reported
```

Task: check that each claim the fix added or rewrote holds against the code at HEAD.

**MEDIUM** — D1, Finalize-landing bullet: "naming the way forward: the operator runs `lym loom step` from a host shell in the worktree."
- Summary: the way forward can be refused as `busy` while the tented driver still holds the run lock, and the fix never says the driver lets go of the run after the landing refuses.
- Evidence:
  - `internal/shedverbs/step.go:28-31` defines `KindBusy`: "the run lock held by a live driver or another `step` invocation", and step "leaves it to its holder".
  - The Go driver stays a live process: `spawnDetachedDrive` in `internal/loomcli/drivewiring.go`, which loops through `RunUntilStop` in `internal/shedverbs/step.go:288`.
  - So the host-shell step works only if the refused landing stops or parks the driver first. The fix states that nowhere, and I could not confirm it from the code.

The other added or rewritten claims hold:
- **D1 intake import:** `intakeImport` writes the board through `ImportIssue` before `CommentAndClose`. A failed close returns `ErrFields` carrying the `close` payload (`internal/boardcli/intake.go:426-491`).
- **D1 landing runs inside `lym loom step`:** both drivers run Finalize there. `RunUntilStop` runs `loom step` as a child with the loop's flags (`step.go:307`), so the child keeps its parent's tent. `lym loom step` exists (`internal/loomcli/cli.go:411`).
- **D2 run lookup:** `findRunByStrand` matches `RunState.StrandGUID`, which a run start sets from `strand.GUID` (`run.go:773`).
- **D2 account record:** claudeengine's launched-account record exists (`readLaunchedAccount`, `internal/shuttleengine/claudeengine/accountenv.go:121`).
- **D6 Constraint:** `new_hosts` writes one event per start, keyed by the budget alone, naming the first host past it (`budget.go:108-110`). `host_bytes` writes one event per host, keyed by budget and host (`budget.go:118`).
- **Support-log round 2 facts:** each matches the files cited.

Tool calls:
1. Read `intake.go:426-492`, `step`/`drive` `Use` lines and the `RunUntilStop` exec: needed to check the import's write order and how the driver runs a step, which my context lacked.
2. Read the `RunUntilStop` body: my context had no shedverbs code.
3. Read the `KindBusy` definition in `step.go` and the `readLaunchedAccount` signature: needed to test the way forward and the account-record claim.

I created no throwaway repositories.
