# Probe the host before a host wait, and sleep none under the refs lock

After a network drop, every process that needed the remote-refs lock could stall for up to an hour.
One holder of `.git/lym-remote-refs.lock` slept out the machine-wide wait on github.com while the others queued on it,
and no call reached the host to clear the wait once the network was back.

With this change:

- A call facing a standing wait first probes the host with a short `ls-remote`.
  A host that answers clears the wait for the whole machine.
  If it does not answer, a call whose limit the remaining wait would pass is refused as owed without sleeping,
  and any other call sleeps at most `hostwait.ProbeInterval` before it probes again.
- `HoldRemoteRefs` waits out the host wait on origin before it takes the lock.
  A wait longer than the call's limit is not slept:
  the lock is taken with the wait still standing.
- While the lock is held, a remote call that meets a standing wait probes once
  and, if the host does not answer, returns an owed `*GitError` without sleeping.
- A process that installs no limit, such as a daemon or a detached pusher,
  now waits at most `hostwait.LongestWait` in all per remote call, instead of as long as the wait keeps growing.

## Design decisions

- `hostwait.Gate.Wait` takes the probe as a new argument. The time of an unanswered probe counts against the limit.
- A host that refuses the probe counts as answering, since the network to it works.
  The probe runs under its own deadline and passes the pause gate like any remote call.
- The no-sleep hold (`gitexec.HoldHostWaitsUnslept`) covers the whole process,
  so a call on another goroutine also refuses a standing wait while the lock is held.
  It applies to `TryHoldRemoteRefs` too.
- The wait for the lock itself in `HoldRemoteRefs` stays unbounded.
  No holder sleeps a host wait under it, and each holder's remote calls have their own deadlines.
- `gitexec.SetHostGate` and `gitexec.SetHostProbe` are exported only as test seams for `internal/gitrepo`,
  and both are on the test-only-code allowlist.

## To check by hand

- `HoldRemoteRefs` (`internal/gitrepo/remoterefslock.go`) takes the lock through `lock.AcquireWriteLock`
  with no limit of its own, so only each holder's time is bounded.
  Check that this is enough.
- Check that `TestHoldRemoteRefs_PassesTheHostWaitAndPauseGateBeforeTheLockAndSleepsNeitherUnderIt`
  in `internal/gitrepo/remoterefslock_integration_test.go`
  pins the order: host wait first, then the lock, and no sleep under it.
- No real network drop was reproduced.
  The new tests stub the host probe, so the real `ls-remote` probe against an unreachable and a returning host
  is worth a run.

## Merge danger

**Door:** two-way
**Blast radius:** gitexec
