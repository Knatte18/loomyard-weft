---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed host-written sentinels in the stores cannot work: the test server mounts its RAM root in its own mount namespace, so a host write never reaches it (the first run failed on the missing trees directory, and with the masks removed the ls facts still came back empty). The test reads each store's mask from the runner's mount table instead, `trees=masked` and `builds=masked`. The ServerFileMasks subtests and export are removed as proposed."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1, F2, F7 (`internal/gatecli/farmssh.go`, commit 411c582b1):
  step 4 stops every root server by `pkill -u root -f '^{install}/'`, drops a RAM-root mount that lacks the farm user's `uid=` before anything chowns it, runs `mkdir -p`, no longer passes `{ramroot}` to `install -d`, and ends with `mountpoint -q {ramroot} || mount {ramroot}`.
  Step 3 installs unless every package is installed.
  Verified that `restartAs` execs with the binary's path as argv[0] (`internal/farmserve/restart_linux.go:18`), so an updated root server also matches the F2 pattern.
  The script has not been run on a WSL farm.
- F7 follow-up (171078eb5): a self-check fork found a package installed for two architectures counted twice by `grep -cx installed`.
  Step 3 now lists `${Package} ${db:Status-Status}`, keeps the installed lines and counts them with `sort -u`.
- F1 follow-up (5692f6bb): `docs/gate-farm.md` says the setup script drops the root server's RAM root with the trees, builds and caches it held.
- F3: reworded the four sites (`internal/gateslot/doc.go`, `internal/farmserve/language.go`, `docs/languages.md`, `internal/farmlisten/state.go`), in f116a65ca and a wrap fix e6063f0dc.
- F4 (`internal/farmserve/namespace_integration_linux_test.go`, `serve_test.go`, `export_test.go`): `TestRunnerNamespacesAndMounts` asserts `trees=masked` and `builds=masked`, read from the runner's mount table.
  Removed the two `ServerFileMasks_` subtests from `TestRun` and the `ServerFileMasks` export.
  Red-checked: with the store masks removed from `serverFileMasks`, `lym gate test --tier 1 ./internal/farmserve -- -run TestRunnerNamespacesAndMounts` failed with `trees = "open"` and `builds = "open"`; after restoring `serve.go`, `git diff` was empty and the test passed.
- F5: `_lym/landing/summary.md` says `**Door:** one-way`; `lym loom validate-description` answers ok.
  The file sits under `_lym`, so it is not committed.
- F6 (`internal/farmserve/probe.go`, `probe_test.go`, `export_test.go`): `Probes.EffectiveUID`, set to `os.Geteuid` in `DefaultProbes`, feeds `probeNotRoot` in `ProbeMachine`.
  `TestProbeNotRoot` became `TestProbeMachineRefusesRoot`, which calls `ProbeMachine` with uid 0 and uid 1000 and checks whether the error carries the root refusal.
  `ProbeMachine` runs at tier 0, where the namespace probe fails on the empty runner binary with `exec: no command`.
  Red-checked: with `probeNotRoot(1000)` in place of the field's call, `lym gate test --tier 0 ./internal/farmserve -- -run TestProbeMachineRefusesRoot` failed on the uid 0 row (`refused as root = false; want true`); after the restore, `git diff` was empty.
- F8 (`cmd/lymfarm/main.go`, `internal/farmserve/sandbox_linux.go`): `serveCommand` calls `LimitCoreDumps(opts.StandIns)`; the command doc and the comments say only the test-only mode keeps a lower hard limit.
  The twin comment in `internal/gaterun/child_unix.go` is reworded (c1913d776).
- F9: an empty commit (ed756fa03) carries the `Loosened-Check: TestServerReusesItsRAMRoot` trailer.

## Disputed

None.

## Deferred

None.

## Rulings

None.

## Self-check

- fix-code-correctness, LOW, a package of several architectures counts more than once in step 3: fixed (171078eb5).
- fix-code-correctness, LOW, the deleted `ServerFileMasks_TheInstallDirectoryAloneWithNoRAMRoot` row leaves the empty-RAM-root branch untested: fixed differently, no change.
  The branch masks the install directory alone; the rubric excludes a case no break of which loses data or lands wrong code, and the reviewer's accepted fix removes the helper-only test.
  A row would need the removed export back.
- fix-consistency, LOW, `docs/gate-farm.md` omits that the old RAM root and its stores are dropped: fixed (5692f6bb).
- fix-affected-set, LOW, `internal/gaterun/child_unix.go:28` still describes a production server that keeps a hard limit below 1: fixed (c1913d776).
- fix-proposal: no findings.
  Its unverified F2 argv[0] fact is read at `internal/farmserve/restart_linux.go:18`: the restart passes the binary's path.
  Its unverified F7 multiarch case is the one the F7 follow-up fixes.
