---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gitrepo/remoterefslock.go:64
    summary: The Goal's third idea asks for a limit on every wait and names the unlimited flock queue behind HoldRemoteRefs as part of the cause, but lock.AcquireWriteLock still waits without a limit; the change description declines this on the writer's own authority.
    fix: "Leave the code in place and defer this to the run's parent, who chooses one of two options. (a) Accept the bound the flock queue now gets indirectly: no holder sleeps a host wait, and each holder's time is capped by the remote calls' deadlines and the reconcile's RetryBound. (b) Bound the flock wait in HoldRemoteRefs (internal/gitrepo/remoterefslock.go:64) so that a timeout returns a *GitError that IsTransportFailure reads as owed, or another error the caller can report. Unverified: whether internal/lock offers a timed acquire. Only AcquireWriteLock and TryAcquireWriteLock were read."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gitrepo/remoterefslock.go:59
    summary: "No test catches a break in the fix for the incident path: HoldRemoteRefs waiting out origin's host wait before the flock, and refusing rather than sleeping a host wait while the lock is held. The gitexec tests call HoldHostWaitsUnslept directly, and the gitrepo lock tests use local-path origins, which have no host."
    fix: "Defer this to the run's parent, who chooses one of two options. (a) Accept the gap. (b) Build the missing seam and test. The host-gate and probe setters SetHostGateForTest and SetHostProbeForTest live in internal/gitexec/export_test.go, which internal/gitrepo tests cannot reach. Building the test means moving them into a test-support package under internal/testkit/, per PATTERN-test-only-code and PATTERN-test-isolation. Then add one row or assertion to an existing tier-1 HoldRemoteRefs test in internal/gitrepo/remoterefslock_integration_test.go. Give origin a network URL with a standing wait and a fake probe that returns false. Assert that the wait was slept before the lock was taken (lock free during the fake Sleep), and that a remote call under the held lock returns the host-wait *GitError without sleeping."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hostwait/hostwait.go:107
    summary: Gate.Wait adds only each nap to waited and never the probe's own time, up to probeDeadline (20s) per probe. The limit therefore undercounts how long the caller really blocks, and a refusal under the remote-refs lock costs up to 20s, not happening at once as the change description says.
    fix: "In Gate.Wait (internal/hostwait/hostwait.go), read g.Now() before and after probe() and add the difference to waited, so that the limit check counts the probe's time. In _lym/landing/summary.md, under the 'No host-wait sleep under the remote-refs lock' bullet, replace 'it is refused at once' with 'it is refused after one probe of at most 20 seconds'."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:112
    summary: "The Remote-refs lock background owns the lock's ordering rules but still says only that the taker passes the pause gate before the lock. It does not say that the taker first waits out origin's host wait, or that a remote call made under the lock refuses a standing host wait instead of sleeping it."
    fix: "In pattern/PATTERN-gitrepo-client-boundary.md, under '## Remote-refs lock', add a bullet after the pause-gate bullet. The bullet says that the taker first waits out the machine's host wait on origin, then passes the pause gate and takes the lock. It also says that while the lock is held, a remote call of the process probes the host once and is refused as owed, instead of sleeping a standing host wait."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitexec/hostgate_integration_test.go:50
    summary: "TestRemoteHost's failure message still names remoteHost, which the diff renamed to remoteRepository, so the message names a function that no longer exists."
    fix: "In internal/gitexec/hostgate_integration_test.go:50, change the format string from \"remoteHost(%v) = %q; want %q\" to \"RemoteHostForTest(%v) = %q; want %q\"."
---

### [MEDIUM] The flock queue on the remote-refs lock still has no limit

**Location:** `internal/gitrepo/remoterefslock.go:64`
**Issue:** The Goal names the unbounded queue on `.git/lym-remote-refs.lock` as part of the cause, and its third idea asks to "Give every wait a limit, so a call returns an error the caller can report instead of hanging."
The diff puts a limit on the host wait only.
`HoldRemoteRefs` still calls `lock.AcquireWriteLock` with no bound.
The change description's "Design decisions" section declines this on the writer's own authority, and no ruling backs that choice.
The holder no longer sleeps a host wait, so the queue is bounded indirectly by the holder's own deadlines.
Whether that bound is enough is a scope call for the parent.

### [MEDIUM] No test guards the lock ordering that caused the incident

**Location:** `internal/gitrepo/remoterefslock.go:59`
**Issue:** This is the path that broke on 2026-12-16: a holder slept a host wait under the lock while every other caller queued behind it.
The diff fixes it in `HoldRemoteRefs`: `AwaitRemoteHost` runs before `pauserecord.Admit` and the flock, and `HoldHostWaitsUnslept` is held until release.
No test reaches that code.
The new `AHoldUnderALockOthersQueueOn` row in `TestRunGit_ACallWhoseHostWaitOutlastsTheLimitRunsNoGit` calls `gitexec.HoldHostWaitsUnslept` itself.
The `internal/gitrepo` lock tests run against local-path origins, which reach no host.
Dropping the `AwaitRemoteHost` call, or moving it after the lock, would therefore pass every test.
The gitexec test seams sit in `export_test.go`, out of reach of gitrepo tests, so a test needs a new test-support seam first.
That makes it the parent's call.

### [LOW] The probe's own time is not counted against the limit

**Location:** `internal/hostwait/hostwait.go:107`
**Issue:** `waited` grows only by `nap`.
Each probe can block for up to `probeDeadline` (20s), and that time never counts against the keep-warm cap or the `LongestWait` default.
Under the remote-refs lock, the summary says a call "is refused at once", but it first runs a probe of up to 20s.

### [LOW] The rule background for the remote-refs lock does not state the new ordering

**Location:** `pattern/PATTERN-gitrepo-client-boundary.md:112`
**Issue:** `PATTERN-daemon-wakeups.md` and `gitrepo/doc.go` state the new invariant: wait for the host, then take the lock, and sleep no host wait while it is held.
The background that owns the lock's rules still describes only the pause-gate order.

### [LOW] A test failure message names the removed `remoteHost`

**Location:** `internal/gitexec/hostgate_integration_test.go:50`
**Issue:** The message `remoteHost(%v) = %q; want %q` names a function that the diff renamed to `remoteRepository`.

## Rejected

- The probe runs once a minute with no backoff, which could be read against PATTERN-daemon-wakeups' "backs off while idle". Rejected: the host wait is now bounded at `LongestWait` in all, so it is no unbounded loop, and the pattern background the diff updates describes the one-minute cadence.
- The unslept hold covers the whole process, so another goroutine's push refuses a standing wait while the lock is held. Rejected: the hold is documented on `HoldHostWaitsUnslept` and in the change description. It applies only while the host fails its probe, the refusal keeps the work owed, and it mirrors the process-wide pause admission under the same lock.
- `AwaitRemoteHost` spawns an extra `git remote get-url` on each lock take. Rejected as a finding: the read is local and cheap, and `runCoreWithin` already makes the same read for each remote call.
