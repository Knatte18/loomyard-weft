---
dispositions:
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "The hooks are held in atomic.Pointer values, not the plain package variable the fix proposed, since the uninstall can run while hosted pusher goroutines still read the hook. Each hook also stands ahead of the test-binary check, so a test reaches it with no other seam. The rest is as proposed."
---

## Changes

- **F11** (`b542782cb`): `reasonHolderInProcess` names a dobby restart as the way forward.
  `HolderState` carries `InProcess`, and `noteTakeoverFailed` writes the new reason for such a holder.
  The `AHostOfItsPushers` row of the takeover test expects it.
- **F12** (`3bba4ee01`): the `pusherCmd` comment above `gitrepo.SetPushRoundWindow` is reworded as ruled.
- **F13** (`3bba4ee01`): `boardengine.InstallHostedBoardPusher` and `fabricengine.InstallHostedPusher` route the board and records pusher starts.
  `HostPushersInProcess` installs both, and each helper starts the target through `runpusher.Start`.
  `HostInProcess`'s doc is narrowed to the starts of its own package.
  The spawn tests of both engines gained a hosted row.
  The change description names the board starts and the two hooks, and passes `lym loom validate-description`.
- **Self-check, F13** (`7d58109ca`): the two hosted start helpers log a failure.

## Self-check

- fix-code-correctness, LOW (hosted start errors are not logged): fixed as proposed.
- fix-code-correctness, LOW (no test covers the wiring in `HostPushersInProcess`): deferred, reason below.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Test state

The gate could not run most of this round: no farm was connected to the farm listener for peer `septim`.
No raw test command was run in its place.

- At `7d58109ca`, tier0 of `internal/boardengine`, `internal/fabricengine`, `internal/loomcli` and `internal/runpusher` ran locally once and passed: 3406 passed, 0 failed, 66 skipped.
- The `--guards` step never completed, so no fix commit had a green `--guards` call behind it. Each passed `go vet` on its packages and `lym loom lint-comments`.
- tier1 never ran, so `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess` with the F11 expectation has not run at all.
- Not red-checked, because the gate refused the call:
  `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess`, `TestSpawnSync_RegistersUnderTheHubOwner` and `TestSpawnDetachedPush_StartsNoPusherInsideATent`.
  The temporary breaks were restored and `git status` is clean.

## Verify gate after the report

The verify command failed with exit code 1 (`.lym/verify/verify-10.log`): no listed peer could take tier1, because no farm was connected for peer `septim`.
The log names no failing test or finding in the code, so no code was changed for it.
A later `lym gate test --tier tier1` over the four changed packages was refused the same way.
The verify runs after it (`.lym/verify/verify-11.log` and `verify-12.log`) failed with the same refusal.
`ly:orch` answered that the farm on `septim` needs the operator, to wait for its mail before rerunning, and not to use `--host local`.

## Disputed

## Deferred

- **Gate run owed.** A farm must be connected (`lym gate status` shows the cause), then
  `lym gate test --guards ./internal/boardengine ./internal/fabricengine ./internal/loomcli ./internal/runpusher`
  and `lym gate test --tier tier1` over the same packages must run.
- **Test of the hook wiring in `HostPushersInProcess`** (self-check, LOW).
  It needs a new non-parallel test in `internal/loomcli`, which could not be run or red-checked without the gate.
  It closes once the gate runs: install the host, then expect `boardengine.SpawnSync` over a hub with no prime to return an error,
  and `fabricengine.SpawnDetachedPush` to return an error other than `ErrSpawnUnderTest`.

## Handed to the parent

## Rulings
