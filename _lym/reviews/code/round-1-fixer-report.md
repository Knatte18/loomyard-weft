---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1 (`eb0c997a5`): `runFarmStart` in `internal/gatecli/farmssh.go` reads the listener first and runs the narrowed refusal only when none is live.
  A read error is refused with a re-run way forward.
  `startFarmListener` keeps its own refusal, so a listener that dies between the read and the start still refuses.
  Every write `runFarmStart` makes sits under the Bolt checkout's `.lym`, which the narrowed domain grants whole with write.
  Not verified: that the narrowed domain lets `ssh` connect to the farm machine.
  `docs/overview.md` says a narrowed session keeps the area's grants outside the hub.
- F2, F3 (`39ac88c9d`, one commit since both change `internal/tendercli/deps.go`):
  - `PushOwed` in `deps.go` answers `false, nil` for another pair in a narrowed session, so `pairsToPush` drops the pair silently.
  - `starter.start` in `internal/runpusher/start.go` exempts the board target from the narrowed skip.
  - The row `ANarrowedSessionReadsNothingForTheBoard` in `start_test.go` is now `ANarrowedSessionStartsTheBoard`, expecting a spawn.
  - The `Start` doc, `runpusher/doc.go`, `PATTERN-pair-remote.md`, `docs/overview.md` and the comment above `PushPair` say the board's pusher starts too.
- F4 (`531e021e7`, `9bb3d8cee`): `TestHubDeps_ANarrowedSessionLeavesOtherTargetsToTheTick` in `internal/tendercli/cli_test.go`, a tier 1 test over a hubforge hub, since `HubDeps` lists worktrees through git.
  It sets the narrowed variables with `t.Setenv`, so it does not run in parallel, and says why.
  The pair holds an unpushed commit, so an owed read that is not skipped answers true.
  It asserts `PushOwed` answers `false, nil` and the two push seams answer `ErrSpawnSkipped`.
- F5 (`fa6077f74`): the `spawnOwed` doc and the `PushPair` and `PushPrimeRecords` field docs in `internal/tenderengine` carry the `ErrSpawnSkipped` contract.

Red-checks:
- `TestStart/ANarrowedSessionStartsTheBoard`: with `t.Kind != KindBoard` removed from the narrowed condition, it failed at `start_test.go:210` with no spawn where one was wanted.
- `TestHubDeps_ANarrowedSessionLeavesOtherTargetsToTheTick`: with the `PushOwed` guard removed, it first passed, because a fresh hub owes nothing.
  I seeded an owed commit, and it then failed with `PushOwed("pair") = true, <nil>; want false, nil`.
  Both breaks were restored by edit, and the tree then matched the commit.
- Not red-checked: the `PushPair` and `PushPrimeRecords` guards of that test.
  Without them the real seams spawn or fail under the test binary, which the test also reports.

Gates: tier 0 over `internal/runpusher`, `internal/tenderengine` and `internal/gatecli` passed before the commits.
The tier 1 test passed after the restore, and `lym loom lint-comments` reported nothing.

## Gate repair

The verify gate failed `TestFarmPair` at tier 1: `ssh -G` read the host's `/etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf` and exited 255 on its owner.
The root-destination step of `internal/gatecli/pair_integration_linux_test.go` ran `lymbin.Run` with the host's ssh config.
It now runs under `isolatedSSH`'s path entry through `lymbin.RunWithEnv`, which reads an empty config, as the comment above it says.
No finding's change caused the failure.
`TestFarmPair` passes at tier 1 after the change.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

No fork came back without a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
