---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/farmserve/apt_integration_linux_test.go#TestAptGetUpdateContract
    summary: "The simulate-missing recording is now committed (b8bde4fc5), but no test reads it: TestAptGetUpdateContract still runs only the real apt-get update. The acceptance criterion's apt-get -s install half is therefore still missing. The change description's design decision \"No apt-get -s install contract\" says no such answer was recorded, which is no longer true."
    fix: "In TestAptGetUpdateContract in internal/farmserve/apt_integration_linux_test.go (package farmserve), after the update comparison, run the real apt-get a second time. Use the same `program`, the same `cmd.Env` (aptEnv(os.Environ()) plus APT_CONFIG=config) and the same SysProcAttr user and mount namespace, with args `-s install lym-no-such-package`. Collect its exit code and output into an aptAnswer as the update run does. Compare it with `recordedAnswer(t, \"simulate-missing\")`: require equal exit codes (the recording holds 100) and `aptCause(got) == aptCause(recorded)`, which for the recording is `E: Unable to locate package lym-no-such-package`. Update the test's doc comment to say it also runs the simulated install of a package the sources lack. In _lym/landing/summary.md, drop the design decision \"No `apt-get -s install` contract\". Under Tests, list the simulated install in the tier1 contract bullet and add `simulate-missing` to the Recordings bullet. Unverified: that the real apt-get -s install inside the namespace, against the empty file: source, exits 100 with that exact E: line. I did not run it."
  - id: F2
    carries: F11
    severity: LOW
    class: design
    location: internal/farmserve/connection.go#finishProvision
    summary: "Leases of equal priority can still reach the scheduler out of arrival order. finishProvision closes c.provisioned and takes c.waiting under c.mu, then calls queueLease for the waiting leases after it unlocks. A lease that arrives in that window sees c.provisioned closed in requestLease, so the reader goroutine calls queueLease for it at once. The scheduler can then insert it ahead of leases that arrived before it."
    fix: "In finishProvision in internal/farmserve/connection.go, set c.down first, then drain c.waiting in a loop, and close c.provisioned only once the waiting list is empty. Each pass takes c.mu, swaps c.waiting with nil and closes c.provisioned only when the list it took is empty. It unlocks, and when the list was not empty it calls queueLease for each taken lease in order, then loops again. requestLease keeps appending to c.waiting until the close, so every lease that arrives during the drain queues behind the earlier ones. Keep requestLease's direct queueLease call for leases that arrive after the close. Unverified: a deterministic test of the window. It needs the reader goroutine to deliver a lease between the unlock and the drain, and no existing seam in connection gives that."
prior:
  - id: F1
    status: resolved
    answer: "provision in internal/farmlisten/provision.go closes held.conn and sends no FrameGoEnd when writeGoRoot fails. TestAFailedGoSendClosesTheConnectionWithNoEndFrame cuts the stream at an entry boundary and fails on an end frame. On the farm, a closed connection closes the spool, so unpackFiles fails and storeGo renames nothing."
  - id: F2
    status: resolved
    answer: "storeGo refuses a distribution without a regular bin/go and replaces a version directory that lacks one under goStoring. TestStoreGoKeepsADistributionOnlyWithItsGoBinary covers all three cases."
  - id: F3
    status: open
    answer: Ruled in scope, and the recording now exists, but no test reads it; carried as F1.
  - id: F4
    status: resolved
    answer: "TestUnpackFilesRefusesASymlink reaches the links=false branch. Without that branch, writeEntry would make the link and return no error, so the test would fail."
  - id: F5
    status: resolved
    answer: "TestFindGo covers a version the farm lacks, a version that is no release and a kept version. Removing either refusal branch changes the refusal text or the returned binary, so its row fails."
  - id: F6
    status: resolved
    answer: "Fixed differently, and the rebuttal holds. TestALeaseThatWaitsForAFailedProvisionIsRefusedWithItsCause asserts the lease sits in c.waiting, then asserts the refusal names the install cause. Removing the down branch of queueLease would call the nil scheduler and fail the test."
  - id: F7
    status: resolved
    answer: "provision runs toolBelowFloor after forgetToolLines. TestProvisionRefusesAToolStillBelowTheFloorAfterTheInstall covers git and tmux."
  - id: F8
    status: resolved
    answer: "The guard sits at the top of provision. TestProvisionIsSentOnlyToAFarmOfThisProtocol asserts the frame counts over an in-memory pair."
  - id: F9
    status: resolved
    answer: "run returns ctx.Err() before reading the exit code, and TestInstallerStopsWaitingOutALockWhenItsContextEnds asserts context.Canceled."
  - id: F10
    status: resolved
    answer: "Run calls removeGoStaging. TestRun's AGoStagingDirectoryAnEarlierServerLeftIsRemoved row checks that the staging directory is removed and the kept version stays."
  - id: F11
    status: open
    answer: The waiting goroutines are gone, but a lease that arrives between the close and the drain still jumps the queue; carried as F2.
  - id: F12
    status: resolved
    answer: "TestRun's AHelloListsTheKeptGoAndThePackagesTheCallerNamedBefore row asserts GoVersions [go1.99.0] and Packages [gcc] in the second Hello."
  - id: F13
    status: resolved
    answer: Fixed differently, and the rebuttal holds. The cancellation test was added, and the non-lock row needs a recording that does not exist.
  - id: F14
    status: resolved
    answer: "TestBeginProvisionRefusesWhatItCannotMeet covers a body that does not decode, a Go version that is no release and an ignored second Provision."
  - id: F15
    status: resolved
    answer: "internal/gateslot/doc.go now describes gate.farm.packages."
  - id: F16
    status: resolved
    answer: "internal/gatecli/doc.go now names the go env read, the Go send and the down reason for a farm that takes no run of this hub."
  - id: F17
    status: resolved
    answer: "The doc comment of TestReadInstalledPackagesContract no longer says the recording holds dpkg."
  - id: F18
    status: resolved
    answer: "The tier1 test TestCallerGo pins the version form and a root that holds bin/go."
---

### [MEDIUM] The apt-get -s install contract still reads no recording

**Location:** `internal/farmserve/apt_integration_linux_test.go#TestAptGetUpdateContract`

**Issue:** The record's acceptance criteria ask for a tier1 contract test that runs the real `apt-get -s install` of a package the sources lack.
That test must compare the run's exit code and the output the installer reads with the recording.
Commit b8bde4fc5 adds `testdata/apt-get/simulate-missing`, recorded on Septim for exactly this purpose, and lists it in `SOURCES.md`.
No test in the package reads it, though: grep finds `simulate` only in `SOURCES.md`.
The contract test still runs only `apt-get update`.
The change description's design decision says the half was left out because no answer was recorded, and the diff now disproves that.

### [LOW] A lease that arrives during the drain jumps the waiting leases

**Location:** `internal/farmserve/connection.go#finishProvision`

**Issue:** `finishProvision` closes `c.provisioned` and takes `c.waiting` under `c.mu`, unlocks, and only then hands each waiting lease to `queueLease`.
`requestLease` runs on the reader goroutine.
A lease it reads in that window sees the channel closed, so it calls `queueLease` at once, and `scheduler.request` inserts it by priority and then by call order.
The new lease can therefore reach the scheduler before waiting leases of equal priority.
The scheduler's contract is "a higher priority first and then by arrival", and this breaks it.
The window is narrow, and the effect is only order, never a lost or doubled answer.

## Focus verdicts

- Go distribution transfer: no partial tree can be kept.
  The listener sends `FrameGoEnd` only after `writeGoRoot` and `archive.Close` succeed, and closes the connection otherwise.
  The spool returns EOF only after an end frame, and a closed connection closes the spool through the `AfterFunc`, so the read fails.
  `storeGo` renames `dist` to `<Go dir>/<version>` only after a whole unpack that holds a regular `bin/go`, and it always removes the staging directory.
  A kept version without a regular `bin/go` is absent from `goVersions`, so the listener sends it again, and `storeGo` removes the old directory and renames the new one in its place.
- Provision lifecycle: each lease is answered once.
  A lease cancelled while it waits leaves `c.runs`, so `queueLease` either sends no refusal or cancels the scheduler request it just made.
  A connection that ends mid-Provision closes the Go spool, and an install that is already running finishes under `serverCtx`.
  I found no deadlock: `queueLease` never holds `c.mu` across `scheduler.request`.
  Arrival order has the residual race carried as F2.
- Gating: `(*hub).provision` returns early for another protocol version.
  `(*machine).provision` reports ready without an install only when `packagesToInstall` found nothing to install, which already covers git and tmux below the floor.
  After an install it checks the floor again.
  A version line that does not parse, including an empty one, is admitted, as toolfloor's contract says.
  `(*installer).run` returns `ctx.Err()` once the context has ended.
- Refusal tests: the symlink, `findGo` and waiting-lease tests each reach the branch they name, and each would fail without it (see the prior answers for F4, F5 and F6).
