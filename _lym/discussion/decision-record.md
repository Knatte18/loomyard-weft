## Goal

Stop a running action, tell the orch and the operator how it went, and settle a script that replaces lym

Takes: The runner, the run record and the settling decision of action-runner, and the board's reading of what waits on an action from action-entry-kind. The task away-for-auto-and-slack has landed: away is now a state of each orch, and the knock-offs of D8 follow it through the existing path with no rule of their own.
Delivers: D10: whole. D4: the runner's reads of the stop mark before the script and before any outcome. D5: the settling rows on a stop mark, and replaces_lym whole: its config key, the wait for the dobby to run the installed binary, the host that cannot re-exec and the 30 minutes. D8: whole; the entries still held join the failed line with action-landing-holds, which adds them to the board's reading of what waits on an action. The wait reason of hibernate and of a hub pause names the action while its runner holds the land lock.
Exports: The stop of internal/actionengine, called by the verb lym action stop. The relay kind of a failed action in internal/relayengine and its stencil, used by the dobby's report. The event kinds of the start and the settling in internal/hubevents, recorded by the dobby's step. The key replaces_lym, read by the settling.

## Scope

The part changes these packages:

- internal/dobbyengine (about 330 changed lines)
- internal/actionengine (about 250 changed lines)
- internal/actioncli (about 130 changed lines)
- internal/beamcli (about 90 changed lines)
- internal/relayengine (about 60 changed lines)
- contracts/stencils (about 40 changed lines)
- internal/hibernatecli (about 40 changed lines)
- internal/hibernateengine (about 30 changed lines)
- internal/hubevents (about 20 changed lines)
- internal/actionconfig (about 20 changed lines)
- cmd/lym (about 10 changed lines)
- docs (about 20 changed lines)

## Decisions

### D4 — A detached runner runs the script, and landings wait for it

Decision: the dobby starts one runner process per action run, through a hidden verb of a new module `action`.
The engine is `internal/actionengine` (new) and the verbs are in `internal/actioncli` (new).
The runner is detached, registered under the hub's owner in `internal/runproc`, and moves into a scope of its own, outside the dobby's memory cap.
Where no scope starts, as on Windows, on a host with no user bus or after a refused start,
the runner goes on where it was started and logs the cause, as the dobby does in `internal/dobbyengine/scope.go`.
On a host whose dobby did get a scope, the script then counts against the dobby's memory cap.
On Windows the runner holds a named kill-on-close job of its run through `proc.HoldNamedJob`, as `internal/shedverbs/loop.go` does.
Unlike that loop, a runner that cannot hold its job ends as failed before it takes a lock, since nothing could then end its script.
It works in this order:

1. It claims its run by writing its process into the run record.
2. It takes the hub's land lock, waiting without a limit, and then the parent lock of the prime's branch, queued as any landing is.
3. It waits for the prime's tracked files to be clean, and pulls the prime under the prime lock.
4. It asks the landing pusher to push, and waits until origin holds the prime's HEAD.
5. It checks that the entry still is `running` with its run id, and ends without running the script otherwise.
   It also reads, with both locks held, whether a front task is open in the prime and whether an adopt hold stands,
   and ends as "not started" when either is so.
   It then reads the script's command and settings from the config; a script gone by then ends as failed with the reason D3 gives.
6. It reads HEAD, which is the commit the action runs on, and records it.
7. It runs the command through the platform shell in the prime, with no strand name in the environment, with the output in a log file.
   The shell ends when the runner dies: on Linux by the parent-death signal, on Windows with the runner's named job.
   Its process group is recorded with its pid, group id and start time.
   At `timeout_min` the runner ends the script.
8. It reads HEAD again, writes the outcome to its run record, and frees both locks.

The runner reads the stop mark (D10) right before step 7 and again right before it writes any outcome.
When a mark stands, it runs no script, and it records the failure "stopped by" with the caller,
never a success, an exit code or "not started".

A pause that covers the hub, seen in any wait of steps 2 to 4 or right before step 7, frees both locks at once.
The run then ends with the outcome "not started", as it does for an open front task or an adopt hold found in step 5.
The clean wait, the prime lock, the pull and the push wait each have a limit of 10 minutes.
The parts the `Land` row already has are shared with it, not written twice.
The outcome is a success only when the script exits 0 and HEAD is still the recorded commit.
Every other end is a failure that names its step: a job that Windows refused, a wait that ran out, a refused pull, a script gone from the config, a shell that did not start, a timeout, the exit code, a moved HEAD, or a stop.

Landings into the prime's branch therefore wait while a script runs, whatever the script.

Rationale: the parent lock is the one thing every landing, hub pull and parent reset already waits for, so the named commit is the one the script saw.
The land lock keeps a `Land` row's pull and `landing.deploy` from running at the same time.
A paused landing keeps its parent lock, and a hub pause is confirmed only once the land lock is free, so a runner that waited through a pause would block it for good.
A commit made by hand in the prime takes no lock, and a forced lock release lets a landing in; the second read of HEAD catches both.
It also catches the case where `tools/deploy` finds HEAD moved, installs nothing and exits 0.
Bound: from the moment the runner has the parent lock, landings wait at most 40 minutes plus `timeout_min`, and D10 can end it sooner.
`Land` rows wait from the moment it has the land lock.
The deploy step of `lym adopt root` takes no land lock.
It runs only on a machine that takes the prime over, so it meets a running action only when the prime left that machine and came back during the script.

### D5 — The runner records, and the dobby settles

Decision: the runner writes only its own run record, in a directory of the hub's `.lym` scratch per action and run id, beside the log.
It never writes the board and sends no mail.
On each tick the prime's dobby reads the record of the `running` action and settles it:

- success: status `done`, with the commit it ran on and the time kept on the entry;
- failure: status `failed`, with the commit when one was recorded;
- "not started" and no stop mark: the empty status, with the release and its stamps kept;
- "not started" and a stop mark: `failed`, with "stopped by" and the caller;
- a stop mark (D10), no live runner and no outcome: `failed`, with "stopped by" and the caller;
- a stop mark, a live runner and no outcome: nothing yet;
- no live runner, no stop mark and no outcome: `failed`, with "the runner ended without an outcome";
- a run started on another machine, as after `lym adopt root`: `failed`, with "the outcome is unknown here" and that machine's name.

A recorded outcome wins over a dead runner, and the dobby reads whether the runner lives before it reads the outcome.
A success or a failure on record also wins over a stop mark:
the runner reads the mark before it writes (D4), so no outcome the stop caused is on record as anything but "stopped by".
"Not started" does not win, since the action would then start again although it was stopped.
A runner counts as dead only once it has claimed its run and is gone, or has not claimed it within a minute.
Before the dobby settles a dead runner, it ends what is left of the script's recorded process group with `proc.KillTree`,
as `endStrayLine` in `internal/gatecli/detachfront.go` does.
On Windows that call ends nothing, and the runner's named job, which closed with it, has already ended all but a process that broke away.
Bound: a process the script moved out of that group is not ended, and between the runner's death and that tick the script may run on with the locks free.

A settling write applies only while the entry still carries the run id it judges.
It is lym's own write, whatever strand name the dobby inherited from the session that started it.
It passes the release guard of D6 and never sets the operator's stamp.
Nothing ever starts a failed or unknown run again by itself, since a script need not be safe to run twice.

With `replaces_lym` on, the dobby settles a success only once it runs the installed binary itself.
It compares the binary its own process image started from with the installed one at that moment, not through the re-exec watcher's two-reading rule.
Until then the entry stays `running`.
Where the dobby cannot re-exec, on Windows or after a failed re-exec, it settles at once, and the report says that the dobby needs a restart.
It does the same once 30 minutes have passed since the recorded success without a re-exec.

Rationale: a renamed-over binary leaves the running processes on the old file, so the runner lives through the deploy.
A record that the next dobby reads needs no process to live through it, and `internal/runproc` keeps no exit code.
A held run does not delay the re-exec: a Batten pass over a waiting run yields after one check (`internal/battenshed/innerrun.go`), so it keeps no pass in flight.
Other passes can: the dobby holds new ones for 4 minutes (`reexecHoldBound` in `internal/dobbyengine/reexechold.go`),
and after that it waits for a moment with nothing in flight, which a busy hub may not give; hence the 30 minutes.
Waiting for the re-exec means that, within that limit, a task that waits for the new version starts from a dobby that runs it.
Setting it off spares every other script that wait.

### D8 — What the orch and the operator are told

Decision: every line goes to the prime's orch through the run relay, at every level.

- Done: an information line with the handle, the script and the commit.
- Failed: a new relay kind that gives the orch the step, with the failed step, the commit, the last 40 lines of output, the log's path, and the entries still waiting or held.
  The instruction tells the orch to find the cause and then release the action again, or to put it to the operator.
  For a script with `operator_release` it names only the operator's release.
- A draft whose waits are all met: one line per episode, so that a forgotten release does not hold tasks in silence.

For a script with `operator_release`, the last two are also a knock-off to the operator, without any script output.
The hub's event record gets an event at the start and one at the settling, both important.

Rationale: a failure is a stop, and what waits on the action stays waiting until someone acts.
Output can hold secrets, so it stays on the machine.

### D10 — `lym action stop` ends a running action

Decision: `lym action stop <slug>` writes a stop mark with its caller into the run's directory, and then ends the runner and its script through `internal/runproc`.
On Windows it ends the runner's named job through `proc.TerminateNamedJob` instead, since every end of `internal/runproc` signals nothing there.
The dobby settles the action from the mark, or from the "stopped by" the runner recorded (D4, D5).
The verb refuses when an outcome is already recorded, and names it.
It refuses when the machine on the entry is not this one, and names that machine as the place to run it.
The operator and an orch may run it, and a run's agent is refused.

Rationale: a hanging script blocks every landing into the prime's branch, and `timeout_min` may be long.
Bound: it ends only the runner of the named action, and it never marks anything done.
What the script had already done stays done.
On Windows a process the script leaves running on purpose, such as a farm listener it restarted, ends with the runner, after a stop and after a normal end alike:
the job lets go only of a process started with the breakaway flag, which `proc.Detach` does not set.
Evidence for the process ends of D4, D5 and D10: `internal/runproc/end.go`, `internal/proc/tied.go`, `internal/proc/namedjob_windows.go`,
`internal/verifyrun/tie_linux.go` and `internal/verifyrun/tie_other.go`.

## Constraints

- `Land` in `internal/battenshed/land.go` takes the land lock by polling without a limit, so it waits for an action and does not halt.
  No code takes the land lock while it holds the parent lock: only the `Land` row takes it, and `internal/hibernatecli/deps.go` probes it.
  The order in D4 therefore cannot deadlock in lym's own steps.
  The pusher's parent reset (`resetUnderParentLock` in `internal/runpusher/parentseams.go`) makes one attempt at the parent lock and never waits.
  When the pusher owes such a reset, step 4 of D4 runs out after 10 minutes, the action fails with that step named, and the pusher makes the reset once the lock is free.
- A script that calls a lym verb which waits for the prime's parent lock or the land lock waits for its own runner, until `timeout_min` ends it as failed.
- Hibernate and a hub pause wait while the land lock is held, so they wait for a running script.
  Their wait reason names the action when an action holds the lock.
- `internal/parentlock` grants a dead owner's lock to the next in the queue, so a killed runner blocks no landing.
  The runner's owner record names no pair path, as the pusher's parent reset does in `internal/runpusher/parentseams.go`.
- `tools/deploy` refuses a dirty tree and a HEAD that origin lacks.
  Steps 3 and 4 of D4 prevent the refusal of a changed tracked file and of a HEAD that origin lacks.
  An untracked file that git does not ignore passes step 3 and still fails `tools/deploy`, whose `dirtyError` reads `git status --porcelain`;
  the action then ends as failed with that output.
  It restarts no dobby; the dobby re-execs itself once no pass is in flight.
- With a release key, `tools/deploy` runs the release gate, which takes gate slots and never the parent lock, so it does not wait for the runner that started it.
- A record a newer or an older lym wrote is read tolerantly: the runner may be the old build and the dobby that settles the new one.
- An older lym reads a board that holds an action, but leaves it out of the rendered files, and its landings do not see the holds.
  A run's driver started before the install does not see them either, and as a batch leader it can land a held run.
  Every machine of the hub therefore runs the new release, and every driver started before it has ended or restarted, before the first action with holds is made; the docs say so.
- An action's statuses are plain words and never the run form `<state> · <row>`, so no code that looks for runs takes one for a run.

## Auto-mode assumptions

- The writer's own picks where the entry leaves the choice open: that landings wait for every script (D4), the 60-minute default (D2), the 7 days (D9), the stop verb (D10) and keeping `landing.deploy` (D11).
- That only the operator writes the `action` module (D2) goes beyond the entry's text, and is what makes "no agent releases it" hold.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - action-news-age-drops-failed-report (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D5: the settling is a pure decision over read facts, with a row for each case D5 lists, an unclaimed run inside and past its minute, a stop mark with a live runner, which settles nothing yet, and a `replaces_lym` success past its 30 minutes included. Tier0.
- D5: a script with `replaces_lym` that renames a new file over the binary leaves the action `running` until the dobby runs that binary, and then `done`. In the flow of the new package.
- D8: a done, a failed and a forgotten draft action each hand the relay the stated line once, and only the last two of an `operator_release` script make a knock-off, with no output in it.
- D10: stopping a running action ends the script's processes, frees both locks and settles it as failed with the caller named; a run's agent is refused, and so is a stop after a recorded outcome.
- Review: D4, D10: on Windows the runner holds its named job and the stop verb ends that job; the verb refuses on a machine other than the entry's.
- Review: Constraints: the wait reason of hibernate and of a hub pause names the action while its runner holds the land lock.
