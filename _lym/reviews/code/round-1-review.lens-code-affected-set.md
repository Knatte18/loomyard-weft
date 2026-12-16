```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what else calls, reads, asserts or describes it, and report what the diff leaves wrong.

**Per change, the set found and whether it is covered:**

1. **`hostwait.Gate.Wait` gained a `probe` parameter.**
   - Every caller is updated: `awaitHost` (`internal/gitexec/hostgate.go:176`), the `internal/hostwait/hostwait_test.go` call sites, `internal/gitexec/hostgate_test.go:61` and the checker in `internal/gitexec/hostgate_integration_test.go`. Covered.
   - Docs: `internal/hostwait/doc.go`, `pattern/PATTERN-daemon-wakeups.md` and `pattern/PATTERN-pair-remote.md` all describe the probe and the one-minute nap. Covered.
2. **`hostwait.ProbeInterval` (new) and `probeHostWithLsRemote`'s 20 s deadline.**
   - `summary.md` and the two pattern files quote "a minute", which matches `ProbeInterval`. Covered.
   - The probe spawns through `runSpawning` → `runAttempt`, so it is confined and runs under freeze like any remote call (`gitexec.go` `runAttempt` lines 19–30). It is not one of PATTERN-gitrepo-client-boundary's unconfined exceptions. Covered.
3. **`remoteHost` renamed to `remoteRepository`, which now returns the URL.**
   - Production callers `runCoreWithin` and `AwaitRemoteHost` are updated, and so is `RemoteHostForTest` in `export_test.go`. Covered.
   - One stale failure message in `TestRemoteHost` (`internal/gitexec/hostgate_integration_test.go:50`) still prints `remoteHost(%v)`, a function that no longer exists. Not covered (finding 1).
4. **A missing limit now means `LongestWait` in all, where it used to mean unbounded.**
   - Updated: `SetHostWaitLimit` doc, `awaitHost` doc, `gitexec/doc.go:49`, `cmd/lym/main.go` `installHostWaitLimit` comment, and `PATTERN-daemon-wakeups.md`.
   - A search for leftover "in full" or unbounded host-wait wording in `internal`, `cmd`, `pattern`, `PATTERN.md` and `docs` found none. Covered.
5. **`HoldHostWaitsUnslept` and `AwaitRemoteHost` are new; `HoldRemoteRefs` and `TryHoldRemoteRefs` now wait for the host first and take the unslept hold while the lock is held.**
   - Callers: `originreconcile.go:455` (`judgeAgainstOrigin` takes both repositories' locks in turn), `hostgit.go:271` (`TryHoldRemoteRefs`), `withRemoteRefs` (`FetchWithArgs`, pulls, push tracking-ref writes) and the test callers. No signature changed, so every caller compiles unchanged.
   - `judgeAgainstOrigin`'s doc ("waits for up to opts' RetryBound") is still accurate. Covered.
   - Docs: `gitrepo/doc.go:72-73`, `remoterefslock.go` and `PATTERN-daemon-wakeups.md` are updated.
   - The rule background that owns the remote-refs lock, the "Remote-refs lock" section of `pattern/PATTERN-gitrepo-client-boundary.md:104-128`, still lists only the pause-gate order. It does not say the taker waits for the host first or that no host wait is slept under the lock. Not covered (finding 2).
6. **The new test seam `SetHostProbeForTest`** sits in `export_test.go`, a test file, so it is consistent with PATTERN-test-only-code. Covered.
7. **Commit messages.**
   - `ca4cdbd` carries `Root-Cause:` naming the defect the diff removes: `Gate.Wait` slept with no call to the host in between.
   - Neither commit carries a `Pattern-Departure:` trailer, and no listed PATTERN entry forbids the Goal's way, so none is needed.
   - The directive declares no PATTERN changes, so nothing has to land under "Declared PATTERN changes landed".
   - Covered.

**Findings:**

1. **LOW, consistency**: `internal/gitexec/hostgate_integration_test.go:50`. `TestRemoteHost`'s failure message still names the removed function: `t.Errorf("remoteHost(%v) = %q; want %q", ...)`. The diff renamed `remoteHost` to `remoteRepository` and `RemoteHostForTest` now calls `hostwait.HostOf(remoteRepository(...))`, so the message names nothing that exists. Evidence: `internal/gitexec/hostgate_integration_test.go:50`; diff piece 002, lines 148–153.
2. **LOW, consistency**: `pattern/PATTERN-gitrepo-client-boundary.md:104-128`. The "Remote-refs lock" background, which owns the lock's rules, still describes only "passes the pause gate before it takes the lock". The diff's new invariant is stated only in `PATTERN-daemon-wakeups.md` and `gitrepo/doc.go`: `HoldRemoteRefs` waits out origin's host wait before the gate and lock, and remote calls refuse rather than sleep while the lock is held. Evidence: `pattern/PATTERN-gitrepo-client-boundary.md:112-115`; `internal/gitrepo/remoterefslock.go:44-48,59,69`.

I created no throwaway repositories.

Tool calls:
1. Searched `internal`, `cmd`, `pattern`, `PATTERN.md` and `docs` for leftover "in full" host-wait wording, for markdown naming the host wait, and for references to `remoteHost(`. My context had not searched beyond the diff's files.
2. Grepped `PATTERN-lym-files.md`, `docs/overview.md`, `PATTERN.md` and both package docs for host-wait wording, and read `TestRemoteHost`'s body. Its message line is unchanged, so it was not in the diff pieces.
3. Grepped `runSpawning` and `runAttempt` for freeze and confinement, to check the probe's spawn against PATTERN-gitrepo-client-boundary. My context held only `runSpawning`'s signature.
