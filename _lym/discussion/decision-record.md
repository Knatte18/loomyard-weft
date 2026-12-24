## Goal

The dobby starts an action, a detached runner runs its script under the landing locks, and the dobby settles it

Takes: The kind, the config module, the release stamp and the depends_on rules of action-entry-kind. The waits and effects of the Land row are unexported today, in internal/battenshed/land.go and internal/battencli/land.go: this part exports them over a small seam and leaves the Land row calling them. Today's Land pulls under the prime run lock, which D4 calls the prime lock; the runner takes it beside the parent lock. internal/beamcli/dobbydeps.go, internal/battencli/wire.go and internal/dobbyengine/loop.go are at or near their length limit, so the new step and its wiring go into files of their own. An end of every process of the hub's owner in internal/runproc must spare or knowingly end the runner. Where the script process starts, use verifyrun.RunTied.
Delivers: D3: the start by the prime's dobby with every condition, the order of release, the status running with run id and machine, and the failure of an action whose script left the config. Its rules on a write of depends_on are in action-entry-kind, and its edge from a held task in action-landing-holds. D4: every step, limit and failure but the reads of the stop mark, which come with action-stop-and-report. D5: the run record, its tolerant reading, the end of a dead runner's stray script, and the settling of success, failure, not started, a dead or unclaimed runner and a run of another machine. The rows on a stop mark and on replaces_lym come with action-stop-and-report. Of D6: the start of an operator_release script only on a stamp that names the entry's script, and the return to draft otherwise. Of D9, which action-landing-holds completes: the commit and the settled time on the row, and the prune that keeps a done action for 7 days after it settled.
Exports: The runner of internal/actionengine, called by the hidden verb of internal/actioncli. The start of a runner and the reading of a run record, called by the dobby's new step through internal/beamcli. The start write and the settling write of internal/boardengine, called by the same step. The shared clean wait, pull and push wait of internal/battenshed and internal/battencli, called by the Land row and the runner. The runner's role in internal/runproc, registered by the runner.

## Scope

The part changes these packages:

- internal/actionengine (about 880 changed lines)
- internal/actioncli (about 220 changed lines)
- internal/dobbyengine (about 300 changed lines)
- internal/boardengine (about 190 changed lines)
- internal/battenshed (about 100 changed lines)
- internal/beamcli (about 90 changed lines)
- internal/battencli (about 60 changed lines)
- internal/hubview (about 10 changed lines)
- internal/runproc (about 10 changed lines)
- cmd/lym (about 20 changed lines)
- docs (about 30 changed lines)
- pattern (about 50 changed lines)

## Decisions

### D3 — The prime's dobby starts an action

Decision: the dobby of the prime starts an action, on the prime's owner machine, once all of this holds:

- its status is empty, which means released, and it is not parked;
- every `depends_on` is met, by the rules a task's are judged by;
- no pause covers the hub, no adopt hold stands, no catch-up is owed, no replaced binary holds the passes and no front task is open in the prime;
- no other action is `running`.

A write that adds to an action's `depends_on` an entry under an open beam is refused,
and the refusal names the outermost open beam above it as the entry to wait on:
a done member of a beam has landed only into its beam, so its code is not yet in the prime.
The board's own rewrites, as D6 lists them, are not refused.
Bound: an entry moved under a beam after that write, or merged into an entry under one, counts as met once it lands there.

Ready actions start in order of release: a release stamps the entry as it stamps a task, but an action takes no place in the task queue.
An action takes no run place and asks no account, so no cap on runs holds it.
The dobby writes the status `running` with a fresh run id and this machine's name, and then starts the runner.
An action whose script the config no longer names settles as failed at its start, with that reason.

A dependency on an action is met when the action is `done`, as for a task.
The edge from a held task to the action that holds it joins the board's cycle check:
a write is refused when a held task would have to land before the action that holds it can start,
directly, through other entries or through a project's members.
The check also counts every action as waiting for every front task of the prime that is not done or abandoned, a draft included,
since an open one holds the action's start.
A write that makes such a front task wait on an action, directly or through a held task, is therefore refused.
Both edges count only for an action that is not `done`, and they serve that check alone:
no task's start waits for them, and a front task holds an action's start only through the condition above.

Rationale: a task starts by the same rules, so the operator learns nothing new.
A front task in the prime means that the prime awaits a repair, which is no moment to deploy.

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
  - anchor-change-ends-waiting-runner (class design, severity MEDIUM, open in rounds 1)
  - claim-between-observe-reads-settles-live-run-failed (class design, severity MEDIUM, open in rounds 1)
  - settling-skipped-off-the-scheduling-path (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D3, D4, D5: one flow over a real hub fixture takes an action from release to `done` once its dependency has landed. It shows that the script ran in the prime at the recorded commit, that a landing tried meanwhile waited, and that a task that waits on the action became ready only afterwards. Integration tier; it is the broad test of the new package.
- D4: in the same flow, a script that exits non-zero, one that outlives its timeout and one that commits in the prime each end as failed with their step named, and the waiting task stays waiting. A pause that covers the hub while the runner waits for the parent lock frees the land lock and leaves the action released, and so does a front task filed during that wait, once the runner has the lock.
- Review: D4: the clean wait, the prime lock, the pull and the push wait each have a limit of 10 minutes, and a failure names the step that ran out.
- Review: Constraints: the dobby and the runner ignore a field of the run record they do not know and take a missing one as unset.

## PATTERN changes

- `PATTERN-action-scripts` — adds: Running a script for a board action: only the detached runner of `internal/actionengine` (new), under the land lock, then the parent lock; it writes its own run record alone, and the prime's dobby settles the entry; only the operator writes the script config.
- `PATTERN-dobby-runs` — changes: Starting or holding a board task's run or an action: only its parent's dobby, started with its orch bar `lym adopt --no-orch`; front tasks only via `fronttask`; an adopt holds the hub until its check is green.
