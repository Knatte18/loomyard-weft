---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed row waits on held-update, whose retries sleep AptRetryPeriod in real time on a built server, so it would take minutes. Instead an internal test drives connection directly over an in-memory farmwire pair, holds the update at its first wait through the installer's after seam, asserts the lease sits in the waiting queue, then lets the install fail and asserts the lease answer's refusal names the install cause."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed guard in serve cannot be tested without a race that passes vacuously on an absent frame. The guard sits at the top of provision instead, and an internal test calls provision over an in-memory farmwire pair, so the absent Provision frame is asserted deterministically."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "The cancellation row is added as its own test, since it needs a context. The row for an update that fails for a cause other than a held lock is not written: none of the recordings update, held-update, held-install and install is such an answer, and the finding says that row waits for a recording and is never hand-written."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
---

# Round 1 fixer-report

F3 is a `decision`-class finding that the run's parent holds, so it is left out.

## Changes

Commits, one per group of findings that share a file:

- `farmlisten: fix F1, F8, F18`, then a follow-up `farmlisten: fix F8` commit from the self-check.
- `farmserve: fix F2, F6, F7, F9, F10, F11, F12, F13, F14, F17`.
- `farmserve: fix F4`, `farmserve: fix F5`, `gateslot: fix F15`, `gatecli: fix F16`.

What changed:

- **F1** `(*hub).provision` logs a failed `writeGoRoot`, closes the connection and returns, so no end frame follows a cut stream.
  `TestAFailedGoSendClosesTheConnectionWithNoEndFrame` runs a listener over a root whose `misc/dangling` link is broken, and fails if an end frame arrives.
  The farm side needs no test of its own: the farm keeps nothing when the connection ends before the end frame.
- **F2** `storeGo` refuses a distribution without a regular `bin/go`, keeps a version directory only when it holds `bin/go`, and replaces one that lacks it.
  `isRegularFile` and `goBinaryIn` are shared with `goVersions`.
  `TestStoreGoKeepsADistributionOnlyWithItsGoBinary` has three rows: replace, keep and refuse.
- **F4** `TestUnpackFilesRefusesASymlink`.
- **F5** `TestFindGo` has the three rows the finding names.
- **F6** `TestALeaseThatWaitsForAFailedProvisionIsRefusedWithItsCause`, with `callerPair` and `connectionOn` as helpers.
- **F7** `(*machine).toolBelowFloor` runs after the install's `forgetToolLines`, and `provision` returns a down cause naming the tool with a way forward.
  `TestProvisionRefusesAToolStillBelowTheFloorAfterTheInstall` has a git row and a tmux row.
- **F8** `provision` returns before it sends anything to a farm whose Hello protocol is not `farmwire.ProtocolVersion`.
  `TestProvisionIsSentOnlyToAFarmOfThisProtocol` has a positive row and a protocol-below row.
- **F9** `(*installer).run` returns `ctx.Err()` as soon as `cmd.Run` returns with a context that has ended.
  No test was added, since the finding is not a coverage gap.
- **F10** `removeGoStaging` runs in `Run` once the lock is held, and removes every `.incoming-*` entry of the Go directory.
  The `TestRun` row `AGoStagingDirectoryAnEarlierServerLeftIsRemoved` also checks that a kept version survives.
- **F11** Leases that arrive before the Provision ends are held in `connection.waiting` in arrival order,
  and `finishProvision` queues them in that order after it closes `provisioned`, under `mu`.
  The per-lease goroutine is gone.
  No test was added, since the finding is not a coverage gap.
- **F12** The `TestRun` row `AHelloListsTheKeptGoAndThePackagesTheCallerNamedBefore`.
- **F13** `TestInstallerStopsWaitingOutALockWhenItsContextEnds`.
- **F14** `TestBeginProvisionRefusesWhatItCannotMeet` has a row for a Provision that does not decode, one for a Go version that is no release, and one for a second Provision.
  The kept-version case is the F2 test's keep row.
- **F15, F16** `gateslot` and `gatecli` package docs.
- **F17** The comment of `TestReadInstalledPackagesContract`.
- **F18** `TestCallerGo`, a tier1 test over the real `go env`.
  The parse error path is left to review, as the finding says.

The self-check's consistency findings also led to doc text in `internal/farmserve/doc.go` and `internal/farmwire/doc.go`.

### Gate repair

The gate refused the round for a comment in `internal/farmlisten/provision.go` whose sentence wrapped across two lines.
The doc comment of `(*hub).provision` now holds one sentence per line.
No code changed, and the gate runs again after it.

### Red-checks

Each added test was run through `lym gate test` in the tier it runs in, with the code it covers broken, then restored.
Every one failed:

- `TestAFailedGoSendClosesTheConnectionWithNoEndFrame`: the close and return removed, so an end frame arrived.
- `TestCallerGo`: the version and root swapped in the parse.
- `TestStoreGoKeepsADistributionOnlyWithItsGoBinary`: the `bin/go` check removed and the old existence check restored, so the replace row and the refuse row failed.
- `TestUnpackFilesRefusesASymlink`: the symlink refusal disabled.
- `TestFindGo/AVersionThatIsNoRelease`: the release check disabled.
- `TestProvisionRefusesAToolStillBelowTheFloorAfterTheInstall`: the floor check removed.
- `TestALeaseThatWaitsForAFailedProvisionIsRefusedWithItsCause`: the lease refusal emptied, so the answer carried no cause.
- `TestBeginProvisionRefusesWhatItCannotMeet`: the decode cause reworded, which failed the decode row; the duplicate guard removed, which made the second Provision panic with a close of a closed channel.
- `TestInstallerStopsWaitingOutALockWhenItsContextEnds`: the cancelled wait returned another error.
- `TestRun` rows for F10 and F12: the staging removal dropped; the remembered packages dropped and the kept-version listing inverted.
- `TestProvisionIsSentOnlyToAFarmOfThisProtocol`: the protocol guard removed, so the protocol-below row read one Provision frame.

## Self-check

- fix-code-correctness, LOW: the F8 test pinned `takesProvision` but not its use in `serve`. Fixed differently: the guard moved into `provision` and the test now asserts the frames.
- fix-consistency, LOW: `internal/farmserve/doc.go` lacked the Go keeping rule and the staging removal. Fixed.
- fix-consistency, LOW: `internal/farmwire/doc.go` lacked the cut-stream rule and the protocol rule. Fixed.
- fix-affected-set, LOW: the same `internal/farmserve/doc.go` gap. Merged with the consistency finding, fixed.
- fix-affected-set, LOW: the same `internal/farmwire/doc.go` gap. Merged with the consistency finding, fixed.
- fix-proposal, LOW: after F1 a distribution that can never be sent whole makes the farm reconnect in a cycle with no down cause. Deferred: the listener's state record is rewritten empty when the connection drops, so naming the cause there is a design call on the record, which the review did not ask for. The listener logs a warning with the cause on each cycle.
- fix-proposal, LOW: after F7 a distro whose git or tmux stays below the floor runs the install again on each connection. Deferred: remembering a failed install across connections is a design the review did not ask for, and the repeated install keeps the farm from reporting ready.

## Disputed

None.

## Deferred

- The two fix-proposal findings above, with the reasons given there.
- The non-lock failure row of F13, which waits for a recording, as noted in its disposition.

## Rulings

None.
