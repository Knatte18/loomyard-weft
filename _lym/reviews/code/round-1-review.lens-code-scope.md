```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the Goal's three ideas. The decision record has no `Added after Discussion` entries.

**Decisions (Goal ideas)**
- **G1.** Probe the host with one short call before sleeping a standing wait, and clear the wait when the probe answers.
- **G2.** Never sleep a host wait while holding the remote-refs lock: wait first, then take the lock.
- **G3.** Give every wait a limit, so a call returns an error the caller can report instead of hanging.

**Changes → decision**
- **C1** (traces to G1): `hostwait.Gate.Wait` gains a `probe` parameter and `ProbeInterval` naps, and a host that answers is cleared through `NoteSuccess`. Files: `internal/hostwait/hostwait.go:26-27,85-126` and `internal/hostwait/doc.go`.
- **C2** (traces to G1): the gitexec probe, made of `hostProbe`, `probeDeadline` and `probeHostWithLsRemote`. It also includes the `remoteHost`→`remoteRepository` refactor that hands the probe its URL, the new `awaitHost` signature, and the `runCoreWithin` call site. Files: `internal/gitexec/hostgate.go:30-34,85-98,149-200` and `internal/gitexec/gitexec.go:263,286-299`.
- **C3** (traces to G3): when a process installs no limit, `awaitHost` now applies a default limit of `hostwait.LongestWait`. Files: `internal/gitexec/hostgate.go:23-25,44-45,169-174`.
- **C4** (traces to G2): `HoldHostWaitsUnslept` and `AwaitRemoteHost`. `HoldRemoteRefs` waits out the host wait before the pause gate and the flock, and both `HoldRemoteRefs` and `TryHoldRemoteRefs` hold the unslept state until release. Files: `internal/gitexec/hostgate.go:54-72` and `internal/gitrepo/remoterefslock.go:44-92`.
- **C5** (forced by C1–C4): doc edits.
  - `internal/gitexec/doc.go` follows C1–C4.
  - `internal/gitrepo/doc.go` follows C4.
  - The `cmd/lym/main.go:183` comment follows C3.
  - The `runCoreWithin` doc follows C2.
- **C6** (forced by C1–C4): pattern background edits.
  - `pattern/PATTERN-daemon-wakeups.md` describes the host wait's sleep, its bound and the behaviour under the lock.
  - `pattern/PATTERN-pair-remote.md` describes the probe.
- **C7** (forced by C1–C4): tests.
  - The `Wait(…, nil, nil)` signature updates in `hostwait_test.go` and `hostgate_test.go`.
  - The new probe test `TestGate_AProbeTheHostAnswersEndsTheWaitForTheWholeMachine`.
  - The new hold row and fake probe in `hostgate_integration_test.go`.
  - `SetHostProbeForTest` and the `RemoteHostForTest` rewrite in `export_test.go`.

**Decisions → changes**
- **G1:** built by C1 and C2.
- **G2:** built by C4.
- **G3:** built only in part, by C3. The remote-refs flock queue keeps no limit (see the finding).

No change lacks a decision: every hunk traces to G1–G3 or is forced by a traced change.

**Findings**

1. **MEDIUM, class `scope`.** At `internal/gitrepo/remoterefslock.go:64`, the wait on the remote-refs flock keeps no limit, so G3 is only partly built.
   - What the Goal asks: it names the unbounded flock queue as part of the cause ("every other caller of `HoldRemoteRefs` queues behind that flock with no limit"). It then asks to "Give every wait a limit, so a call returns an error the caller can report instead of hanging."
   - What the diff does: it bounds only the host wait (C3). `HoldRemoteRefs` still calls the unbounded `lock.AcquireWriteLock(lockPath)`.
   - What the summary claims: the "Design decisions" section of `_lym/landing/summary.md` states that "The wait for the remote-refs file lock itself stays unbounded". That is the writer's own call, and no ruling or `Added after Discussion` entry backs it.
   - Evidence: `internal/gitrepo/remoterefslock.go:64` and `_lym/discussion/decision-record.md:6,11`.
   - Fix: either bound the flock wait so a timeout returns a reportable error, or have the parent rule that the transitive bound is enough. That bound comes from the holder no longer sleeping a host wait, together with the remote calls' own deadlines and `RetryBound`.

I made no tool calls and created no throwaway repositories.
