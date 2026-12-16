# Keep the host wait from stalling git calls under the remote-refs lock

After a network drop, every remote git call on the machine could stand for up to half an hour, long after the network came back.
A network failure starts the machine-wide wait on a host, which doubles on each further failure up to 30 minutes.
`hostwait.Gate.Wait` slept the whole remaining wait without calling the host,
so once every call was asleep nothing could reach the host and clear the wait.
The reconcile of origin made this worse: it runs its `ls-remote` under the repository's remote-refs lock.
It slept the wait inside that lock, and every fetch, pull and push tracking-ref write of the repository queued behind the lock with no limit.

## What changes

- **Probe before sleeping.**
  `Gate.Wait` takes a probe.
  With one, it probes the host before each sleep and before a refusal, and sleeps at most `hostwait.ProbeInterval` (one minute) at a time.
  When the host answers, `Wait` clears the wait for the whole machine and returns, so a waiting call resumes within a minute of the network coming back.
  In `gitexec` the probe is one `git ls-remote <repository> HEAD` with a 20-second deadline that passes the process's pause gate.
  An answer from the host counts as reachable, including a refusal such as failed authentication.
  A transport failure, a timeout or a stall counts as unreachable.
- **No host-wait sleep under the remote-refs lock.**
  `HoldRemoteRefs` now waits out the host wait on origin before it passes the pause gate and takes the lock.
  While the lock is held, through `HoldRemoteRefs` or `TryHoldRemoteRefs`, `gitexec.HoldHostWaitsUnslept` sets the process's host-wait limit to zero.
  A remote call made under the lock then probes the host once and runs if the host answers.
  Otherwise it is refused at once with the existing host-wait `*GitError`, which `IsTransportFailure` reads as owed.
  The reconcile's existing retry bound and its unreachable-origin report then handle it as they handle any transport failure.
- **Every host wait has a limit.**
  A process that installs no limit with `SetHostWaitLimit`, such as a daemon or a detached pusher, now waits at most `hostwait.LongestWait` in all instead of indefinitely.
  Past that, its call is refused as owed, like an agent-facing process's.

## Design decisions

- The unslept hold covers the whole process, as the pause gate's admission under the same lock already does.
  A call from another goroutine of the same process, made while the lock is held, also refuses a standing wait after a failed probe.
  That only happens while the host is unreachable, and the refusal keeps the work owed.
- The wait for the remote-refs file lock itself stays unbounded.
  With no holder sleeping a host wait, each holder's time is bounded by the remote calls' own deadlines and the reconcile's retry bound.
  A fixed bound on the lock would make a slow but healthy fetch fail the callers queued behind it.
- The probe goes through git instead of a raw TCP dial, so it uses the call's own transport, proxy and credentials.
  It also reaches the push URL for a push.

## Tests

- `TestGate_AProbeTheHostAnswersEndsTheWaitForTheWholeMachine` (tier 0) checks four things.
  An answering probe ends a standing wait unslept.
  Unanswered probes sleep one interval each.
  A wait nobody answers is slept out.
  An answer lets a call whose limit would refuse go ahead.
  For each row it also checks whether the record was cleared, through the wait a later failure starts.
- `TestRunGit_ACallWhoseHostWaitOutlastsTheLimitRunsNoGit` (tier 1) has a new row: under `HoldHostWaitsUnslept` with no installed limit, a call probes once, runs no git, sleeps nothing and returns the owed refusal.
  Its existing row now uses a fake probe, so neither row reaches the network.

## Merge danger

**Door:** two-way
**Blast radius:** git
