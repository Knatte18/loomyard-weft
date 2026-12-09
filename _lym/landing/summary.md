# Push on milestones, and back off per host across the machine

A gateway flagged the GitHub traffic of one machine as a brute-force attack and asked for fewer connections.
Two causes stood in the code:
pushes went out on a timer whether or not another machine needed them,
and each branch and hub backed off on its own after a network failure, so a dropped connection was retried many times over.
Both are changed.

## Push on milestones

A records target no longer pushes on a timer.
It pushes when its hub reaches a milestone, or once its owed work reaches a max age.

- A milestone is a row's end, a run's stop or a takeover.
  `runpusher.StartMilestone` marks one for the hub and asks the target's pusher to push at once.
  The transition commits in `battencli` and `loomcli` call it where they called `runpusher.Start`.
- A landing, and a change to the hub's board, still push at once.
  A push-now attempt of the board target, the landing target or a target holding a landing marks a milestone too.
- The milestone is a time kept in the hub's push ledger (`pushledger.MarkMilestone`, `LastMilestone`).
  It only moves forward, and a waiting pusher watches its file, so one milestone wakes every owed pusher of the hub.
  Their pushes still share one git push per repository, as the push round built earlier does.
- The max age is the new machine key `fabric.push_max_age_min`, default 10 minutes.
  It counts from when the target became owed or from its last attempt, and the attempt it ends marks a milestone,
  so work inside a long row is never only local for longer than that.
- The timer's wall-clock push rounds (`awaitInterval`, `nextRound`, `roundAt`) are gone, replaced by `awaitDue` and `nextDue`.
- `fabric.push_interval_s` is now the least time between two pushes of one branch, and `fabric.push_ceiling_s` bounds
  the interval of a refused or otherwise owed push.
  A network failure no longer doubles the interval: the base interval stays, and the host wait below paces the retry.
  The ceiling still caps how long a driven run waits before it re-steps a network failure.

## Machine-wide wait per host

The new `internal/hostwait` package keeps one record per remote host under the per-user state directory (`host-wait`),
shared by every process and every hub on the machine.

- A git network call that fails to reach its host (connection reset, timeout, host unreachable) starts a wait of 2 minutes.
  Each further network failure doubles it, up to 30 minutes, and a success clears it.
- `gitexec` finds the host of each remote command (`remoteHost`, reading the configured URL, the push URL for a push)
  and, before the call runs, waits out any wait standing on that host.
  A local path, a file URL, a loopback host and a remote-helper address reach no host and wait on nothing.
- A failure another process noted after this call started counts it as already in flight and does not lengthen the wait again.
- A refused push, where the host answered, leaves the wait alone and keeps its per-branch backoff.
- A process an agent blocks on installs a cap on the wait (`gitexec.SetHostWaitLimit`, from `cmd/lym/main.go`),
  taken from the role's keep-warm cap.
  A call whose wait would end past the cap runs no git and returns a `*GitError` with `HostWait` set,
  which `IsTransportFailure` reads as owed, so the work stays owed.
  A daemon, a detached pusher and an internal command install none and wait the host out in full.
- `runCoreWithin` reads the host wait before the pause gate marks the call in flight.
  A call a pause held drops the mark and reads the wait again, within the one cap across all its reads.

## Tests

- `runpusher`: a row's end marks a milestone that makes an owed target push (`TestStartMilestone` and the run tests),
  and owed work in a row that has not ended pushes at the max age.
- `gitexec`, `hostwait`: one network failure holds back a call to the same host from another gate over the same directory
  until the wait ends, doubles on a further failure and clears on a success;
  a refused push leaves it alone, and a call whose wait outlasts the cap runs no git.

## To check by hand

- Run `lym` against a real remote while it is unreachable, such as with the network cut,
  and confirm the second hub's push waits on the first's failure rather than failing again.
  No test reaches a real network.
- `internal/gitexec/gitexec.go`, `runCoreWithin`: confirm no host wait sleeps while the call's in-flight mark is held,
  and that one call's waits across a pause hold stay within the one cap.
- `NetworkWaitCeiling` in `internal/loomcli/drivewiring.go` and `internal/battencli/drive.go` still reads `push_ceiling_s`;
  confirm a driven run's re-step wait is still what you want next to the machine-wide wait.

## Merge danger

**Door:** two-way
**Blast radius:** gitexec
