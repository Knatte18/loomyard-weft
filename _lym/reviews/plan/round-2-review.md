---
verdict: BLOCKING
findings:
  - id: F18
    severity: BLOCKING
    class: design
    location: "_lym/plan/02-listener-reports-and-pushes.md:86"
    summary: "A farm of another build that is sent nothing gets no Provision and only BuildDown, which hub.newRelay does not check, so a gate call's lease reaches the farm and waits there unanswered instead of running locally."
    fix: "Add `internal/farmlisten#hub.newRelay` to card 2's **Edit:** list (validate-plan --overlay admits it). In card 2's Intent, state that newRelay refuses a lease with the BuildDown cause while the held farm's BuildDown is set, after the ReleaseDown check and ahead of the Down check, in DownReason's order (internal/farmlisten/relay.go:119-125). In card 2's Tests, the subtest AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild also asks for a lease with gateslot.RequestFarmLease under a context deadline and checks that the refusal names both builds. Unverified: that this assertion fails once the refusal is removed."
  - id: F19
    severity: BLOCKING
    class: design
    location: "_lym/plan/04-farm-takes-pushed-release.md:92"
    summary: "The migration store makes a release running with no restart and closes only the pushing connection, so every other held listener is never offered it (D4), and a second holder of the same release stays refused."
    fix: "(1) In card 5, releaseStore.store signals each change of the stored release, and dialer.serveRuns keeps the connection's last ReleaseHeld and runs offerRelease for it again on that signal. Add `internal/farmserve#dialer.serveRuns` and `plan:internal/farmserve#releaseStore.store` to card 5's **Edit:** list (validate-plan --overlay admits both). The broad test keeps a pin-only receiver connected across the migration store and checks that it installs R0 with no reconnect; unverified: that the rig can connect it before the store, since joinHub needs a running server. (2) In card 4, takeReleasePush of the release the farm already runs (the running serial, its LymSHA256 the build id) refuses no run and closes the connection, so its listener reconnects to a Hello that names the release as running. (3) In card 4's migration bullet, state the failed store: refuseRuns with the cause and way forward, then connection.closeAt after updateRetryAfter, never an immediate close, which would push the plugin tar again about once a second."
  - id: F20
    severity: BLOCKING
    class: consistency
    location: "_lym/plan/02-listener-reports-and-pushes.md:125"
    summary: "releasekit.RecordPlugin hand-writes Claude Code's installed-plugins record, a new stand-in for an outside thing that PATTERN-test-stand-ins forbids."
    fix: "Add `internal/testkit/releasekit/installed_plugins.json` to card 2's **Create:** list (validate-plan --overlay admits it): a recording of Claude Code's installed-plugins record, cut from a real one with no personal path kept, with its source (run or command, date, Claude Code version) beside it in the kit, or marked rebuilt there when no real one can be taken. RecordPlugin copies that file under `home` and writes no content of its own, Plugin returns the ref the recording names, and card 2's tier0 test asserts that lymrelease.PluginInstalled reads that ref from the recording. Unverified: that the card's writer can take a real record, and that the contract test the pattern asks for, which needs Claude Code, can be built in this task."
  - id: F21
    severity: BLOCKING
    class: consistency
    location: "_lym/plan/08-release-docs-and-pattern.md:56"
    summary: "The declared PATTERN-lym-release says another machine's lym installs only as a verified, newer release, but the start script still installs the hub's unverified build on a farm holding no release, and card 8's background names no such exception."
    fix: "In card 8's last paragraph on pattern/PATTERN-lym-release.md, have the section on what stays outside the rule also name: a farm that holds no release takes the starting hub's build, probed but neither verified nor newer (D5), and a farm of a build before this change installs the release's lym from the old update frames without verifying it (D5). The entry's line in PATTERN.md keeps the declared text."
prior:
  - id: F1
    status: resolved
    answer: "Settled by the added entry 'A probe printing another handshake version refuses nothing'; card 6 carries it."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: "Settled by the added entry 'A start with no binary able to run the refuse mode stops with a true way forward'; card 6 carries it."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
    answer: "Settled by the added entry 'The listener-without-release start is tested in TestStartScript'."
---

### [BLOCKING] A lease to a farm of another build is never answered

**Location:** `_lym/plan/02-listener-reports-and-pushes.md:86`

**Issue:** `hub.report` returns true when the builds differ, so `hub.provision` sends no Provision (`internal/farmlisten/provision.go:149`).
Where nothing is pushed, card 2 records the cause in the new `BuildDown` field and names it in `State.DownReason` alone.
The lease path does not read `DownReason`:
`hub.newRelay` refuses on `ReleaseDown`, `Down` and the protocol version only (`internal/farmlisten/relay.go:119-130`),
and the gate call's `listenerLeaser.Farm` reads no down cause either (`internal/gatecli/farmroute.go:68-100`).
The farm gets no `UpdateRequest` from this listener, so its `mismatch` stays empty,
and `requestLease` queues the lease on `provisioned`, which only a Provision closes (`internal/farmserve/connection.go:282-300`).
D5's own example reaches this: a Neve hub on a dev build signs releases, so `standingReleaseCause` returns nothing for it
(`internal/farmlisten/release.go:35-45`) and only `BuildDown` is set.
A farm of a build before this change hangs the same way.
D5 requires the call to run on its own machine, and card 2's subtest checks the down reason alone, so no test catches it.

### [BLOCKING] The migration store strands every other held listener

**Location:** `_lym/plan/04-farm-takes-pushed-release.md:92`

**Issue:** D4 has the farm offer the release it runs to every connected listener that lacks it.
Card 5 offers only from `takeReleaseHeld`, and card 2 sends one `ReleaseHeld` for each connection.
The migration store makes a release running without a restart, and only the pushing connection is closed.
After the old-frames update every listener reconnects while the farm still runs no release,
so those that report before the store completes are never offered it until their connection drops.
The broad test joins its receivers after the store, so it does not see this.
A second holder of the same release is worse off.
Its push arrives once that serial is running, card 4 refuses it as not newer, and `refuseRuns` closes nothing
(`internal/farmserve/connection.go:180-185`), so its hub stays refused although its build is the farm's.
The same bullet also states no outcome for a store that fails.

### [BLOCKING] releasekit adds a hand-written stand-in for Claude Code's record

**Location:** `_lym/plan/02-listener-reports-and-pushes.md:125`

**Issue:** `PATTERN-test-stand-ins` requires what a stand-in for an outside thing answers to be recorded from the real thing,
never written by hand, and says no change adds a stand-in it forbids.
`RecordPlugin` writes Claude Code's installed-plugins record from a ref the test chose.
The hand-written constants in `internal/lymrelease`'s tests predate this task and do not license another.

This line is not a changed hunk of this round.
It is raised because the constraint wins over the incremental rule where the two conflict.

### [BLOCKING] The declared PATTERN entry is broader than what the diff does

**Location:** `_lym/plan/08-release-docs-and-pattern.md:56`

**Issue:** The declared text is "Another machine's lym installs only as a verified, newer release, probed before it runs."
D5 keeps the start script fetching the pairing's build while the farm holds no release (`internal/gatecli/pair.go`, `startScriptRun`),
and card 6 sends a dropped release's farm back to that path.
That build is another machine's `lym`, installed with a probe and no verification.
Card 8's outside-the-rule section names the old start script and the hostile paired machine only.
The entry's text and D5 conflict unless the background file names the exception.

This line is not a changed hunk of this round, and is raised for the same reason as the finding above.

## Rejected

These are new defects below BLOCKING, which this incremental round does not raise as findings:

- Card 6's refuse step records and drops the stored release without checking that the installed file is that release's `lym`,
  so a swap cut before its store can record a healthy release as refused (MEDIUM).
- Card 6 introduces `lym farm refuse-release` and states no bound on what it lets through (MEDIUM).
- Card 5's step 6 expects the first receiver to be offered nothing after the repin,
  while the second key's listener already holds R3 and pushes it at its next connection, so the check races the push (MEDIUM).
- Card 2 changes `joinHub`'s parameters and lists it with no re-sign arrow (LOW).
- Card 8 names `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` as holding the clause on a farm that holds a release,
  and that subtest's farm holds none (LOW).
