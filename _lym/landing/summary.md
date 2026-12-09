# Push on milestones, and wait out network failures per host machine-wide

A network gateway in front of one machine flagged its GitHub traffic as a brute-force attack.
Two things drove the connection count.
Every records branch with anything owed was pushed on a timer (`fabric.push_interval_s`), whether or not another machine needed the work yet.
And an owed push backed off per target, so after a network failure every branch of every hub retried on its own schedule against the same host.

This change pushes records on milestones instead of a timer.
It also makes a network failure against a host hold back every git network call on the machine to that host until a machine-wide wait ends.

## What changes

### Milestone pushes (`internal/runpusher`, `internal/pushledger`)

- The push ledger keeps the hub's last milestone (`milestone.json` beside the entries), and `MarkMilestone` only moves it forward.
- `runpusher.StartMilestone` marks a milestone, asks the target's own pusher to push at once, and then starts that pusher.
  The per-transition status commit seams of both shed modules (`loomcli` and `battencli`) call it instead of `Start`.
  A row's end, a run's stop and a takeover all commit a transition, so each of them is a milestone.
- A records target (the prime's or a pair's) is due at a milestone marked after it became owed and after its last attempt.
  Every target owed by then pushes in that milestone's push round.
- A target that sees no milestone is pushed once its work reaches `fabric.push_max_age_min` (new key, default 10).
  The age counts from when the target became owed or from its last attempt.
  That push marks a milestone itself, so the rest of the hub's owed work goes out in the same round.
  This bounds how long work inside a long row such as Weave stays local only.
- The board's and the landing target's pushes still go out at once, without waiting for a milestone.
  Each such push also marks a milestone, since a board change and a landing are milestones.
- A waiting pusher now also wakes on a change to the milestone file, never within a second of its wait's start.
- The wall-clock round alignment that `e49384891` added is gone.
  Pushers now gather on the milestone, and the round window still collects their pushes into one `git push` per repository.
- `fabric.push_interval_s` keeps its meaning: no target is pushed more than once per interval in force.

### Machine-wide wait per host (`internal/hostwait`, `internal/gitexec`)

- New package `internal/hostwait` keeps one wait record per host under the per-user state directory (`host-wait/`).
  Every hub on the machine shares these records.
- `gitexec` finds the host of each remote subcommand from the command's repository argument.
  A remote name is read as its configured URL, and a command that names no repository reaches `origin`.
  Before the command runs, `gitexec` waits out any wait standing on that host.
- A failure to reach the host, as `IsTransportFailure` reads it (reset connection, timeout, unreachable host, gateway 5xx), starts a two-minute wait.
  Each further network failure doubles the wait, up to thirty minutes.
  A failure of a call that started before the current wait began is already counted and does not double it.
- A call that succeeds clears the wait.
  A refusal from a host that answered leaves the wait unchanged.
- In the pusher, a network failure no longer doubles the target's interval, since the host wait now paces the retry.
  A refused push the remote answered keeps its per-branch backoff, doubling up to `fabric.push_ceiling_s`.

## Design decisions

- **Milestones are marked by the commit seam, not by each caller.**
  Every transition commit is already a row boundary or a stop, so marking there covers a row's end, a stop and a takeover in one place.
  The resume path and the periodic `StartIfAhead` restarts keep plain `Start`, so they mark no milestone.
- **A milestone only applies to work owed when it was marked.**
  Without this rule, a target that became owed after an old milestone would push at once and the timer would effectively return.
  The milestone's own target is covered by the push-now mark that `MarkMilestone` sets.
- **The max age is a config key**, `fabric.push_max_age_min`, a machine key like the other push timings.
  It is a new key, so no reinterpretation is needed.
- **Loopback hosts and local paths never wait.**
  No gateway sits between this machine and them, and many existing tests point `origin` at `http://127.0.0.1:1/...` to simulate an unreachable remote.
  Gating those calls would make every later call to that address in the same test binary wait two minutes.
- **The remote-name lookup spawns `git config` directly inside `gitexec`.**
  It does not go through the exec core, because the core is the caller, and running it there would also consume test hooks that fake `runCommand`.
- **The wait blocks synchronous callers too.**
  A landing push or a fetch made while a wait stands sleeps until the wait ends, up to thirty minutes.
  The requirement is that every git network call to that host waits.

## Tests

- `internal/runpusher/run_test.go` `TestRun` covers the new timing:
  - `AMilestoneMarkedForAnotherTargetEndsTheWait`: a milestone marked through `MarkMilestone` for another target ends a waiting pusher's wait, and the pusher pushes.
  - `AnAttemptWithNoMilestoneSinceItsWorkBecameOwedWaitsTheMaxAgeAndMarksOne`: with no milestone, the pusher waits the max age, pushes, and marks a milestone.
  - `ANetworkFailureRetriesAtTheBaseInterval` covers the interval after a network failure.
  - Existing rows were re-expected for the new schedule.
    `ALandedPushReturnsTheIntervalToTheBase` gained a later owed failure, so the reset to the base interval stays visible.
- `internal/runpusher/newdeps_integration_test.go` checks that the real wait wakes on a push-now mark and on a new hub milestone.
- `internal/hostwait/hostwait_test.go` `TestGate_ANetworkFailureHoldsAnotherHubsCallToTheHostUntilTheWaitEnds` uses two gates over one state directory, standing for two hubs on one machine.
  A failure noted by one gate makes the other's call to the same host wait exactly the first wait and no longer.
  A call to another host does not wait.
  Further rows pin the doubling, the thirty-minute cap, the already-counted early call and the clearing on success.
  `TestHostOf` pins host extraction.
- `internal/pushledger/ledger_test.go` pins that the milestone only moves forward, is no ledger entry, and reads zero on an empty hub.
- `internal/loomcli/pusher_test.go` checks that `fabric.push_max_age_min` reaches the pusher's timing.
- `internal/configreg/configreg_test.go` lists the new machine key.
- No test drives `gitexec`'s host wait end to end against a real network host, since loopback is exempt.
  The gate logic is tested in `hostwait`, and the argument parsing in `gitexec` is held only by review.

## Merge danger

**Door:** two-way
**Blast radius:** pushes
