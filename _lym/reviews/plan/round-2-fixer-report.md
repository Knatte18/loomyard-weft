---
dispositions:
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
  - id: F28
    disposition: fixed
  - id: F29
    disposition: ruling
    reason: "Parent ruling (added entry 'Tiers with memory_mb and --copies calls stay local until D11'): memory_mb tiers and --copies calls stay local; cards 1, 4 and 11 drop their memory fields and rows; TestFarmRunStaysLocal keeps memory_mb and gains --copies. Carried out; the result's memory-cap line stays, since a carried-cap kill still fills it."
  - id: F30
    disposition: fixed
  - id: F31
    disposition: fixed
---

# Round 2 fixer report — plan

Every finding was fixed as proposed except F29, which was settled by the parent's ruling.
`lym loom validate-plan` reports `ok: true`.
The review findings add or change rows in planned tests, none of which exist yet, so no row was red-checked.
The review leaves three points unverified, and the implementation inherits them:
- that F22's and F25's new rows fail once their code is broken;
- that `AmbientCaps` holding `CAP_SYS_ADMIN` lets a process mount under Go's start path, which card 5's tier1 row pins;
- that F30's identity row fails once the stamp is broken.

## Changes

- **F22**:
  - Card 7: the session kills the runner's process group and every process carrying the run's `runEnvKey` entry however the runner ended, including when it ends by itself or crashes. Only then does it remove the run directory and release the slots.
  - Card 7: the runner's `exec.Cmd` gets a `WaitDelay` of the request's pipe wait.
  - Card 7: new row with a script runner that starts a marked `sleep` in a process group of its own and then kills itself with SIGKILL.
  - Card 6: the prebuild's env carries `runEnvKey`.
  - Card 6: `main`'s run mode marks file descriptor 3 close-on-exec before anything starts.
- **F23**:
  - Card 7: a granted run whose `FrameRunStart` never comes, cancelled or with its connection lost, has its run directory removed and its slots released.
  - Card 7: a cancel or lost connection before the runner starts ends the spool wait and the unpack, removes the directory, unregisters the run and releases its slots.
  - Card 7: new row cancelling a run whose tree pipe never ends.
  - Card 8: `runRelay.start` sends `FrameRunCancel` when `tree` fails, with a new `TestRunRelay` row.
  - Card 12: `runFarm` releases the farm lease on every `fallback`, the local reason included, before the local run. The `farmTree` `Write` failure row checks the release.
  - Card 9: the drain bound drops the claim that the farm's deadline bounds a run whose upload is still going, and states what bounds it: its client's upload or closed socket.
  - Card 12: its drain-wait sentence now points at card 9's bound.
- **F24**:
  - Card 6: before any prebuild or command, the runner looks `go` up on its own PATH. When `go` is missing it writes a refusal and runs nothing.
  - Card 6: the claim that a farm without `go` "fails the prebuild" is rewritten to match.
  - Card 6: new row for a runner whose PATH holds no `go`.
- **F25**:
  - Card 5: `lymbin.StartFarm` moves from Uses to Edit and gains `AmbientCaps` holding `CAP_SYS_ADMIN`.
  - Card 5: `openRAMRoot` reads whether a tmpfs is mounted from `/proc/self/mountinfo`. statfs is kept for `freeMB` only.
  - Card 5: the ImpactSummary is updated.
- **F26**:
  - Card 5: the 2 MB file goes under the root's `FarmGoCacheDirName` directory.
  - Card 5: after each start the shell waits until the pid file holds the new server's `$!`.
  - Card 5: `Run` mounts and sweeps before it writes its pid file. Today it writes the pid file right after taking the lock (`internal/farmserve/serve.go:101`).
- **F27**:
  - Card 9: `farmlisten.Options` gains `DrainAfter`, nil meaning `time.After`, for the drain loop alone.
  - Card 9: `TestSocket` keeps `farmwire.DefaultTiming()` and makes its socket directory with `lymtemp.MkdirTemp`.
- **F28**: both card 7 rows that asserted "within the grace" now assert under a deadline no loaded machine can reach.
  - The cancel row: a grace of a minute and a deadline of 30 s.
  - The `dialer.serve` row: a deadline of a minute, with the first unpack still held.
  - The unpack seam is now a field of `dialer`, which `dialer.serve` passes to each `runSession`.
- **F30**:
  - Card 12: `TestFarmRunMatchesLocal`'s fixture declares the module path `github.com/Knatte18/loomyard` and copies `internal/buildvcs`'s non-test sources. Its `cmd/lym` prints `Running()`'s identity, and a `prebuilt_lym` tier checks that identity against the caller's HEAD and dirty state.
  - Card 3: the "no test reads it" sentence is gone. The card now points at that test and states that the package stays standard-library only.
- **F31**:
  - Card 7: the unpack refuses an entry with a `.git` path component.
  - Card 7: the symlink row gains a `.git/info/exclude` symlink case.

## Self-check

- fix-consistency, LOW, card 9 Uses lacks `lymtemp.MkdirTemp`: fixed (added).
- fix-consistency, LOW, card 12 Uses lacks `buildvcs#Running`: fixed (added).
- fix-affected-set, LOW, card 11 never routes `farmRunRequest`'s local reason to `fallback`: fixed. Card 11 now says the local reason returns `fallback`.
- fix-affected-set and fix-proposal, LOW (merged), card 5's stated reason for the existing `StartFarm` callers was stale: fixed. The line now says such a server fails to create `/srv/lf`, or mounts a tmpfs that only its own namespace sees.
- fix-claims, MEDIUM, card 9's bound was short by one grace: fixed. It now states the timeout plus three graces.
- fix-claims, MEDIUM, the cancel row's claim could break if the overdue timer used the fake `After`: fixed. Card 7 states that the overdue end and the grace wait run on real timers.
- fix-proposal, MEDIUM, the session could hang on file descriptor 3 held by a leftover process, and the order of wait and kill was misstated: fixed.
  - A goroutine reads the result pipe from the runner's start.
  - The kill follows the runner's wait or the grace.
  - The result is taken at end of file or one pipe wait after the kill.
- fix-proposal, MEDIUM, the `dialer.serve` row could pass without a runner, and the pre-runner cancel stated no end frame: fixed.
  - The test sends the cancel once the second run's marker file exists.
  - The pre-runner cancel path sends an empty `FrameRunEnd` on a held connection.
- fix-proposal, LOW, dropping the memory-cap line loses a carried-cap kill: fixed. `RunResult` (card 1), card 6's result facts and card 11's `Stops` mapping keep the memory-cap line. `internal/gaterun/command.go:137` sets it from `CarriedCapKilled` with no tier cap.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

- **F29**: the parent ruled option (b), recorded as the added entry "Tiers with memory_mb and --copies calls stay local until D11". Carried out:
  - Card 1: `TierCommand` drops the memory limit, MB and session cap key.
  - Card 4: `Attempt`'s commands leave the memory cap unset, and the `ErrMemoryCap` refusal sentence is gone.
  - Card 6: the sent memory caps are gone, and the start-in-place line is reworded.
  - Card 11: the per-command memory fields and the `memory_mb` row of `TestFarmRunRequest` are dropped.
  - Card 12: `farmRoute` cites the added entry for `memory_mb` and `--copies`, and `TestFarmRunStaysLocal` gains a `--copies` case.
  - The result's memory-cap line stays, because a carried-cap kill fills it without any tier cap (`internal/gaterun/command.go:137`); this is not a memory field the ruling drops.
  - I did not send the parent a flag, because the ruling is neither mistaken nor redundant.
