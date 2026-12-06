# Run the costliest serial tier1 tests of internal/beamcli in parallel

`internal/beamcli`'s tier1 run was held up by its serial phase.
Go runs every non-parallel top-level test, one after another, before any parallel test starts.
Nine tier1 tests ran serially, costing about 7.6 s before the parallel phase began.
This change makes four of them parallel, removing about 6.5 s of serial time,
and removes a fixed one-second sleep from the dobby re-exec test, the longest test in the parallel phase.

## What changed

- **The strand name is cleared once, in `TestMain`.**
  `TestHubIntakeDeps_ReadsTheBoard`, `TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy` and `TestHubDobbyDeps_RunListingPostsARefusedAutonomy` each cleared `agentname.StrandNameEnv` with `t.Setenv`, which kept them serial.
  No test in the package sets that variable, so `TestMain` now unsets it before the tests start, and the three tests run in parallel.
- **`stepAutonomy` takes its directory and its child's environment.**
  It used to read the working directory itself, so its test changed directory with `t.Chdir` and set `FABRIC_SKIP_PUSH` and `BOARD_SKIP_GIT` with `t.Setenv` to stop the `lym config` child from starting detached pushers.
  The verb now resolves the working directory and passes it in, along with a nil environment, so the child inherits the verb's environment as before.
  The test passes the beam's anchor and an environment that carries the two skips, and runs in parallel.
  Before, it was the most expensive serial test (4.3 s), because it also paid for building the `lym` binary on its own.
- **The re-exec test polls at the wait helper's interval.**
  `TestDobby_ReexecsOntoAReplacedBinary` slept a fixed second after each log read, so it noticed the re-exec up to a second late.
  It now reads every 50 ms, the interval `waitUntil` already polls at.
  The dobby's own one-second wake floor still limits how often a wake triggers a tick.
- **Two config-only checks use a plain hub copy.**
  `TestWireDobby_StaleStampReconcilesTheHubBase` and the stale-key half of `TestHubLandDeps_FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig` read only the hub base config.
  They no longer build the beam pair, board entry and pawl run that the landing fixture seeds.

Every test keeps its assertions; none moved tier.

## Design decisions

- The tier0 layer was left as it is.
  Most of the package's decisions already sit behind seams that its 290 tier0 cases test as table rows.
  The tier1 tests that remain exercise real git, config reconciliation, a creel daemon or the built binary, which only a live hub shows.
- Five tests stay serial, each because it changes process-wide state that other tests would see.
  `TestHubDobbyDeps_PrimeTickEnsuresRelay` and `TestHubDobbyDeps_WaitReminders` redirect the credential directory.
  `TestDobbyStatus_ShowsTheIdentityRefusal` clears `HOME`.
  `TestTearDownLeftovers_RemovesALandedAndACancelledPairAndTheirWorkspaceFolders` installs the workspace builder for the whole process.
  `TestHubLandDeps_ParentUnmergedReadsTheUpstreamTip` clears the push skip, which `ParentUnmerged` reads from the environment inside `fabricengine`.
  Together they took about 1.1 s at base (2.4 s in the first run after the change, when the first of them also built the shared hub template).
- `TestDobbyRuns_ReadsTheLandOutcomeTheLandingCommitTheEndedEntryThePairAndTheMotifRecipe` drives `battencli.DobbyRuns` over seven pairs.
  It belongs to that package and is left in place here rather than moved under a concurrent change to `internal/battencli`.

## Measurements

Each run is `-count=1 -v` on the local host, in the order taken.
The machine was shared with other test runs throughout, at a load average of 14 to 21 on 12 cores, so single runs vary by a factor of two.

| tier | commit | run | go test | wall |
| --- | --- | --- | --- | --- |
| tier1 | base | 1 | 9.7 s | 14.4 s |
| tier1 | base | 2 | 13.7 s | 27.4 s |
| tier1 | final | 1 | 5.5 s | 9.3 s |
| tier1 | final | 2 | 16.6 s | 20.8 s |
| tier0 | base | 1 | 0.03 s | 1.0 s |
| tier0 | base | 2 | 0.03 s | 1.0 s |
| tier0 | final | 1 | 0.11 s | 1.2 s |
| tier0 | final | 2 | 0.04 s | 1.3 s |

The final tier1 run 1 meets the 10 s target.
Run 2 does not: it ran under peak external load, and every test slowed with it, the re-exec test from 3.9 s to 12.2 s.
On base, the serial phase alone was about 7.6 s (run 2's per-test times).
After the change it is the five serial tests listed above.

## Merge danger

**Door:** two-way
**Blast radius:** beamcli
