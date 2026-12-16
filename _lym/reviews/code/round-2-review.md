---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: LOW
    class: decision
    location: internal/gitrepo/remoterefslock.go:64
    summary: "HoldRemoteRefs still takes the flock through lock.AcquireWriteLock with no limit of its own, while the Goal asks for a limit on every wait. The arbiter has ruled the gap accepted, and the finding is carried only because it is held by the parent and no added entry settles it."
    fix: "Change no code. The arbiter's ruling arbiter-r1-7a2edc picks option (a): \"Accept the gap (option a). HoldRemoteRefs keeps its unbounded lock.AcquireWriteLock wait.\" Defer the finding to the run's parent as already ruled. The two choices were (a) accept the indirect bound on each holder's time, or (b) bound the flock wait in HoldRemoteRefs so that a timeout returns an error the caller can report. The ruling's premise holds in the code: no remote call sleeps a host wait while the hold from HoldHostWaitsUnslept stands, and each call is bounded by the probe deadline, stallBound and remoteDeadline."
  - id: F2
    carries: F2
    severity: MEDIUM
    class: scope
    location: internal/gitrepo/remoterefslock.go:59
    summary: "The test that the arbiter ruled in scope is not in the diff. Nothing pins that HoldRemoteRefs sleeps origin's host wait before it takes the flock, or that a remote call under the held lock refuses a standing host wait. Removing AwaitRemoteHost or HoldHostWaitsUnslept from remoterefslock.go would break no test."
    fix: "Build what ruling arbiter-r1-45fa13 asks: \"In scope (option b). Add a tier-1 assertion or row to an existing HoldRemoteRefs test in internal/gitrepo/remoterefslock_integration_test.go.\" (1) In internal/gitexec/hostgate.go, add two exported, documented test seams, SetHostGate and SetHostProbe. Each sets the unexported machineHostGate or hostProbe and returns a function that restores the previous value. Each doc comment says that the seam changes process-global state. Let SetHostGateForTest and SetHostProbeForTest in internal/gitexec/export_test.go become thin wrappers that call them. (2) In cmd/lym/testonlycode_linux_test.go, add the entries internal/gitexec.SetHostGate and internal/gitexec.SetHostProbe to testOnlyCodeAllowed, each with a Why naming internal/gitrepo's HoldRemoteRefs test. (3) Extend TestHoldRemoteRefs_PassesThePauseGateBeforeTheLockAndStaysAdmittedUntilTheRelease in internal/gitrepo/remoterefslock_integration_test.go, which is already not parallel. Set the clone's origin URL to https://github.com/o/r.git. Install a hostwait.Gate over t.TempDir() with a fake clock, whose Sleep advances the clock, counts the sleep and uses lock.TryAcquireWriteLock to check that the remote-refs lock is free. Install a probe that returns false. Note a network failure for github.com before HoldRemoteRefs, and assert that the wait was slept (2 minutes in all) with the lock free at each sleep. With the lock held, note a further failure that started at the clock's current time, then call FetchUnderHeldRemoteRefs(\"origin\"). Assert a *gitexec.GitError with HostWait true and no added sleep. Update the test's doc comment and, if its name no longer covers it, its name. Unverified: that the new assertions fail once AwaitRemoteHost or HoldHostWaitsUnslept is removed, so red-check both."
prior:
  - id: F1
    status: open
    answer: "Ruling arbiter-r1-7a2edc accepts the gap and its premise holds in the code, but the finding is held by the parent and no added entry settles it, so it is carried with its class."
  - id: F2
    status: open
    answer: "The ruling put the test in scope. The branch changes neither internal/gitrepo/remoterefslock_integration_test.go nor the test-only-code allowlist, and gitexec exports no host-gate or probe seam."
  - id: F3
    status: resolved
    answer: "Gate.Wait adds an unanswered probe's time to waited and takes it off remaining, so the limit check counts it once. A row in hostwait_test.go pins it, and the change description says the refusal comes after one probe of at most 20 seconds."
  - id: F4
    status: resolved
    answer: "The Remote-refs lock section of PATTERN-gitrepo-client-boundary.md now states the order for a waiting taker and the one-probe refusal under any hold. Both match HoldRemoteRefs and TryHoldRemoteRefs."
  - id: F5
    status: resolved
    answer: "The failure message in TestRemoteHost names RemoteHostForTest."
---

The change does what the Goal asks in code.
A waiting call probes the host before each sleep and before a refusal, and an answer clears the wait for the machine.
`HoldRemoteRefs` waits before the lock, and every remote call under the lock refuses a standing wait.
A process with no installed limit waits at most `hostwait.LongestWait`.
The fixes of round 1 introduced no regression I found.

Checks run on this tree:

- `lym gate test` over `internal/hostwait`, `internal/gitexec` and `internal/gitrepo` passed at tier 0.
- The tests of `internal/gitexec` and `internal/gitrepo` matching `RemoteHost|HostWait|RemoteRefs` passed at tier 1.

### [LOW] The flock wait in HoldRemoteRefs has no limit of its own

**Location:** `internal/gitrepo/remoterefslock.go:64`
**Issue:** `lock.AcquireWriteLock` blocks for as long as another process holds the lock.
The arbiter accepted this in ruling `arbiter-r1-7a2edc`, and the code bears out its premise.
The carry rules let a held finding close only on an added entry, and the record has none.

### [MEDIUM] The ruled-in test of the lock's host-wait order is missing

**Location:** `internal/gitrepo/remoterefslock.go:59`
**Issue:** Ruling `arbiter-r1-45fa13` asks for a tier-1 assertion in an existing `HoldRemoteRefs` test, with exported seams in `gitexec` and allowlist entries for them.
None of these is in the diff.
The new row in `internal/gitexec/hostgate_integration_test.go` calls `HoldHostWaitsUnslept` directly,
and the lock tests in `internal/gitrepo` use a local-path origin, which has no host and never waits.
So the order that the incident broke is pinned by no test.
