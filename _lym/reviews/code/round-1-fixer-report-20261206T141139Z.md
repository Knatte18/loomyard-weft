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
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- **F1** (`internal/tendercli/deps.go`): `PushPair` skips a slug other than the narrowed session's own pair, and `PushPrimeRecords` skips the prime when narrowed.
  Both return `tenderengine.ErrSpawnSkipped` rather than nil, so a lift's report lists the skipped push as neither spawned nor failed (self-check finding below).
  `ErrSpawnSkipped` is new in `internal/tenderengine/resume.go`, and `recordSpawn` records nothing for it.
  Commits: `09823b5fe`, then `f1143389c` for the sentinel.
  Red-check: the new row "a push the seam skips on purpose is listed neither as spawned nor as failed" in `TestResume` (`internal/tenderengine/resume_test.go`)
  failed with the `errors.Is` skip removed from `recordSpawn` (the skip was listed under `SpawnFailed`), and passed once restored.
  `HubDeps` closures have no test seam in `tendercli`, so the narrowed branches themselves are covered by compile and review only.
- **F2** (`internal/hubgeom/areaboot_test.go`): `TestNarrowedSession` asserts `RefuseSpawnOutsideArea(t.TempDir())` returns an error naming a way forward for each narrowed row.
  Red-check: with the `RefuseHubDaemonFromNarrowedSession` call removed from `RefuseSpawnOutsideArea`, `TestNarrowedSession/ATaskSession` and `/AStrandNameThatDoesNotParse` failed
  (`RefuseSpawnOutsideArea() = <nil>`); restored, `git diff` empty.
- **F3** (`internal/gatecli/pair.go`, `farmssh.go`): `runFarmPair` and `runFarmStart` refuse a narrowed session up front, before any write, with the refusal alone.
  `startFarmListener` keeps its own check.
- **F4** (`docs/overview.md`): the area section's line replaced as proposed.
- **F5** (`pattern/PATTERN-pair-remote.md`): line added after line 23's pair, as proposed.
- **F6** (`PATTERN.md`): the closed-area clause reworded as proposed.
- **F7** (`internal/loomcli/peers.go`): `errPeersNarrowed` returned by `readRecord`; `peersShowVerb` prints the reason alone when `errors.Is` matches.

Gate: `lym gate test` on `hubgeom`, `loomcli`, `tendercli`, `gatecli` and later `tenderengine` and `tendercli` passed; `lym loom lint-comments` was clean.

## Self-check

- fix-code-correctness, LOW: a skipped push listed under `Spawned` — fixed with `ErrSpawnSkipped` (merged with the fix-proposal finding).
- fix-consistency: no findings.
- fix-proposal, MEDIUM: the same `Spawned` misreport — fixed as above.
- fix-affected-set, LOW: pusher spawns in `battencli` and `pairteardown` are unguarded — disputed, premise false for a narrowed session:
  those verbs create, land and remove task worktrees, which `docs/overview.md:1115-1116` and `PATTERN-closed-area` keep to sessions with the area's whole domain;
  the lens itself did not establish a narrowed path to them. No change.

All four forks returned a report.

## Disputed

None of the review's findings. The one self-check dispute is named above.

## Deferred

None of the review's findings.

## Gate finding

`TestFarmPair` (tier 1, `internal/gatecli/pair_integration_linux_test.go:481`) failed on the farm machine `septim`.
`ssh -G` there exits 255 with "Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf", so `lym gate farm pair` never reaches the root refusal the test expects.
That is a fault of the farm machine's ssh config, not of this change: no repository file can clear it.
Repeating the test with `lym gate test --tier 1 --host local ./internal/gatecli -- -run TestFarmPair` passed (1 passed, 0 failed), with F3's narrowed check in place.
Closing it needs someone with root on `septim` to fix the owner and permissions of that file (or the symlink target under `/usr/lib/systemd/ssh_config.d/`), then a re-run of the gate on the farm.
No code change was made for it.
The parent ruled the verify's tier 1 runs locally for this change.
`lym gate test --tier 1 --host local` on `gatecli`, `hubgeom`, `loomcli`, `tendercli` and `tenderengine` passed every test, `TestFarmPair` included.
It reported one time-budget finding: `gatecli` took about 140s against its 110s budget, from slow farm tests (`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, `TestFarmListenerLifeCycle`) this change does not touch.
No change was made for it.

## Rulings

None.
