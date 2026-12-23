# Decision record: actions, a board entry that runs a named script

## Goal

The board gets a fourth entry kind, `action`, that runs a script named in the hub's config once the entries it waits on have landed.
It starts no agent and lands no code.
The prime's dobby starts it, it runs in the prime at the parent branch's tip, and it tells the orch how it went.
Other entries can wait on it, and it can hold named tasks back from landing until it is done.
The first use is the deploy of lym itself, which replaces the binary that drives the entry.

## Scope

In:

- the entry kind `action` with handle letter `A`, its fields, board rules, listing, README section and hub view section;
- a hub-wide config module `action` that names the scripts and their settings;
- the start, the detached runner, the settling of the outcome and the report to the orch;
- the hold of named tasks before their landing;
- the operator-only release, and the operator-only write of the script config;
- a verb that stops a running action;
- the glossary, the docs and the PATTERN entries.

Out:

- any change to what `landing.deploy`, `landing.deploy_branches` and `tools/deploy` do;
- an action under a beam: every action's parent is the prime;
- recurring actions, and turning a note, task or project into an action;
- setting up lym's own deploy script in this hub's config, which the operator does from the prime once the change is installed.

## Decisions

### D1 — An action is an entry kind of its own

Decision: `action` joins `task`, `note` and `project` in `internal/boardengine`.

- Its own fields are `script`, the name of one configured script, and `holds`, a list of task slugs (D7).
  It also carries slug, title, brief, body, `depends_on`, `parked` and status.
- It refuses `project`, `labels`, `recipe`, `profile`, `account`, `run_settings`, `touches`, `isolated`, `priority` and every field only another kind carries.
- A write that sets `script` to a name the config lacks is refused, with the configured names in the refusal.
  Only a write that changes `script` is checked, so a script later taken out of the config blocks no other write of the entry.
- `script` and `holds` are refused on every other kind, and no write changes an entry's kind to or from `action`.
- Its handle letter `A` is reserved as `T` and `P` are, so a type label that begins with it is refused.
- A run's agent, the triage agent, the run relay and the autonomy module cannot create or change one.
  The operator and an orch can.
- Only the dobby's start and settling (D3, D5) write the statuses `running`, `failed` and `done`.
  By hand, a status write can only release a draft or failed action, or make a released one a draft again.
  Every status write by hand on a `running` action is refused, through any board verb.
- The existing park rule applies to it.

Rationale: an entry that names a script, never a command line, keeps the command itself out of the board's reach.
A `done` set by hand would meet every wait and lift every hold without the script having run, and a release of a running action would run it twice.
Bound: the config fixes the command line, not the code behind it; a script tracked in the repository changes with a landing.

### D2 — Scripts are named in a hub-wide config module that only the operator writes

Decision: a new hub-wide module `action` holds the open map `scripts`, merged by name, empty as shipped.
Each script has:

- `command`: the shell command, required, in the executable category, as `landing.deploy` is;
- `timeout_min`: how long the script may run, a positive number, default 60;
- `operator_release`: default false (D6);
- `holds_landings`: default false; without it, a write that adds to an entry's `holds` is refused (D7);
- `replaces_lym`: default false (D5).

Every agent session, the hub's orch included, is refused a write of this module.
The refusal reads the strand name as `refuseAgentTrustedLoginsWrite` in `internal/configcli/hubwide.go` does,
but it covers the whole module, in every layer, on `--set`, `--unset` and the editor.
A write of the shipped template, such as a reconcile, sets no value of its caller's choosing and stays allowed.
`stopclass` gets the action row `set-action-script`, `operator` at both levels and closed to overrides.

Rationale: at full autonomy the `set-hub-wide-key` row gives the orch every other hub-wide key.
An orch that could write this module could add a command, or turn `operator_release` off and release the deploy itself.
Bound: the guard reads the session's strand name, so it stops a mistaken write, not a determined agent, as the existing guard does.
A script an action runs has no strand name, so the guard takes it for the operator; the Bound of D6 says what limits that.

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

### D6 — Release, and who gives it

Decision: a new action is a `draft`, as a new task is, and is released by the same verb and the same hub view button.

- Without `operator_release`, the `release-draft` row decides who releases it, and the row's text names actions beside tasks.
- With `operator_release`, the board refuses the release from every session with a strand name, at every autonomy level.
  The refusal names the way forward: the operator releases it in the hub view or in a shell outside any lym session.
- A release by the operator is stamped on the entry, and the stamp keeps the name of the script it was given for.
  Every release writes the stamp anew, so a release by any other session clears it.
  The operator's own change of `script` on a stamped entry puts the new name in the stamp.
  The dobby starts an action whose script has `operator_release` only when the stamp names the entry's script, so a setting turned on later also counts.
  An entry released without such a stamp goes back to `draft`.
- A write by any session but the operator's that changes `script`, `depends_on` or `holds` on an entry with the stamp clears the stamp and makes the entry a draft again.
  This applies to draft, released and failed actions; D9 refuses such a write on a running or a done one.
  Slugs that the board strips or rewrites by itself, at a prune, a removal, a merge or a rename of another entry, do not count as such a write.

Releasing a `failed` action again is the retry, by the same rules.

Rationale: the stamp covers what the operator saw when they released it, so an agent cannot release a harmless script and then point the entry at the deploy.
The stamp names its script because a replay merges an entry field by field (`internal/entrymerge`),
so it can join one machine's stamped release with another machine's change of `script`.
Bound: the check reads the strand name, as D2's does.
An action's script runs with no strand name, as a `landing.deploy` command does, so a lym call it makes passes as the operator's.
Tracked code that an agent landed, run by a script without `operator_release`, can therefore release another action or write the `action` config.
What limits this is that the operator alone names scripts in the config:
the docs tell them to give `operator_release` to every script whose tracked code agents change and that they do not trust with the operator's rights.
Removing an entry the action waits on also ends that wait, as it does for a task.
Removing the action itself meets what waits on it and lifts its holds without the script having run; the `note-remove-merge` row decides who may, and its text names actions.

### D7 — An action holds named tasks before they land

Decision: `holds` names tasks that must not land before the action is done.
A write that adds a slug is refused when the script's `holds_landings` is off, when the slug is no open task, or when it is a front task.
Slugs already on the list are not checked again.
A prune, a removal, a merge and a rename treat `holds` as they treat `depends_on`, and a task that is done, abandoned or gone is nothing to hold.

- The hold stands from the write that names the task until the action is `done` or removed, or the slug is taken off the list.
  It stands while the action is a draft, is parked, waits, runs or has failed.
- A held run works as usual up to `Finalize` and waits there before it joins the landing queue, with no lock held.
  Its board status shows the handle of the action it waits for.
- `Finalize` reads the holds again under the parent lock, right before it moves the parent or merges the pull request.
  A hold found there frees the lock, takes the run's queue entry out and returns the run to the wait.
- A batch leader leaves out a queued run that is held, both when it takes the batch and when it checks its members again right before the move.
  The gather wait does not wait for a held run.
- A held run takes no run place, so the tasks the action waits on can still start.
- The wait honours a pause, and the stall chain reads it as a wait with a cause, as it does a wait for the parent lock.
- A failed read of the board holds the landing and is tried again; it never lets the run through.

Rationale: a run that waits before the queue is in no batch by construction, and the second read closes the gap for a hold written later.
An open front task holds every action's start (D3), so an action that held one would wait for itself.
Bound: a hold written after the read under the lock does not stop that landing.
Nor does a hold stop a pull request the operator merges on GitHub.
A held task whose parent is a beam on another machine is held once that machine has pulled the board.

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

### D9 — Its place on the board

Decision: actions get a section `Actions` in the README, in the hub view and in the static board page, outside every project.
A row shows the handle, the title, the script, what it waits for, what waits for it with held tasks marked as held, the status, and once settled the commit.
`lym board list` gives an open action the layer `Action`.
In another entry's layer it weighs as a task does.
The hub view offers release and removal.
Prune keeps a done action for 7 days after it settled, and then removes it.

While an action is `running`, the board refuses its removal, its rename and any change of `script`, `depends_on` or `holds`.
Once it is `done`, the board refuses any change of those three fields, from every session.
Slugs that the board strips or rewrites by itself, as D6 lists them, go through on a running and on a done action.

Rationale: every landing prunes the done entries, and landings wait for the script, so without the 7 days the finished row would vanish at once.
An edit that made a done action a draft again would unmeet the waits on it, and its next release would run the script twice.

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

### D11 — `landing.deploy` stays

Decision: `landing.deploy` and `landing.deploy_branches` keep their meaning and their code.
Their docs say when to use which: `landing.deploy` for a command after every landing, an action for a script at one chosen moment.

Rationale: the two answer different needs, and `lym adopt root` also runs `landing.deploy` to bring an older lym up to the prime's head.

### D12 — The words

Decision: `internal/heddleengine/glossary.md` gets this line, and `internal/heddleengine/glossary-core.md` its first clause:

- **action**: an entry that runs one script named in the hub's config, in the prime, once the entries it waits on have landed; it has no run and lands no code. Never: job, script entry, deploy task.

The line for **entry** in both files names an action beside a task, a note and a project.

Rationale: `stopclass` also calls its rows actions; the glossary line covers the board's word, and the row id `set-action-script` names the script.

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

- A script that needs hours blocks landings into the prime's branch for as long.
  Such a measurement is better run as a task in a worktree of its own, and the docs say so.
- A held run keeps its worktree, its driver and its session while it waits.
- The task `away-for-auto-and-slack` changes which lines reach Slack while the operator is away.
  D8 posts knock-offs through the existing path only, so whichever lands second follows the other without a new rule.

## Acceptance criteria

Behavior, each met by a test or a new row in one:

- D1: the board accepts an action with a configured script, gives it handle `A1`, and refuses an unknown script, each field of another kind, a kind change either way, a type label that begins with `a`, and a creation or change by a run's agent. A `done` by hand is refused, and so is every status write on a running action. An entry whose script has left the config still takes other writes. Tier0, in the board's existing tables.
- D2: a write of the `action` module is refused from an orch session and a run's session, on `--set`, `--unset` and the editor path, and accepted with no strand name; a script with no command or a timeout below 1 fails the config check. Rows in the existing config tables.
- D3: a pure decision over read facts starts an action only when every condition holds, and never two at once; a `depends_on` or `holds` write that closes a cycle is refused, also through a project's members and through a front task that waits on an action; a `depends_on` write that names an entry under an open beam is refused with the outermost open beam named. Tier0.
- D3, D4, D5: one flow over a real hub fixture takes an action from release to `done` once its dependency has landed. It shows that the script ran in the prime at the recorded commit, that a landing tried meanwhile waited, and that a task that waits on the action became ready only afterwards. Integration tier; it is the broad test of the new package.
- D4: in the same flow, a script that exits non-zero, one that outlives its timeout and one that commits in the prime each end as failed with their step named, and the waiting task stays waiting. A pause that covers the hub while the runner waits for the parent lock frees the land lock and leaves the action released, and so does a front task filed during that wait, once the runner has the lock.
- D5: the settling is a pure decision over read facts, with a row for each case D5 lists, an unclaimed run inside and past its minute, a stop mark with a live runner, which settles nothing yet, and a `replaces_lym` success past its 30 minutes included. Tier0.
- D5: a script with `replaces_lym` that renames a new file over the binary leaves the action `running` until the dobby runs that binary, and then `done`. In the flow of the new package.
- D6: an orch session's release of an `operator_release` script is refused; the operator's is accepted; an orch's later change of `script`, `depends_on` or `holds` makes it a draft, and a prune does not. An orch's later release clears the operator's stamp, and a stamp that names another script than the entry's starts nothing and makes the entry a draft. Tier0 rows.
- D7: a held run at `Finalize` joins no queue and no batch, lands once the action is done, and is stopped by a hold written while it waited for the parent lock; an unreadable board holds it; it takes no run place. In the existing flows of `internal/landingshed` and the dobby's slot table. The board refuses a front task in `holds`, and any addition for a script without `holds_landings`. A held task that is renamed stays held. Tier0 rows.
- D8: a done, a failed and a forgotten draft action each hand the relay the stated line once, and only the last two of an `operator_release` script make a knock-off, with no output in it.
- D9: a running action refuses removal, rename and a change of `script`, `depends_on` or `holds`, and a done action refuses a change of those three fields. The prune by the `Land` row of a task the action waited on succeeds while the action runs. Prune keeps a done action for 7 days and then drops it, with its dependents still ready. The rendered README and the hub view list it under `Actions`.
- D10: stopping a running action ends the script's processes, frees both locks and settles it as failed with the caller named; a run's agent is refused, and so is a stop after a recorded outcome.
- D11: the existing `landing.deploy` tests pass unchanged.

Read by the reviewer:

- Review: D12: both glossary files carry the lines.
- Review: D2, D4, D6, D7: `docs/overview.md` describes the module, its config, who releases, what waits while a script runs, the hold and its bounds, and the rule that every machine and driver is updated first. Its worked example is lym's own deploy: `./update-plugins.sh` with `operator_release`, `holds_landings` and `replaces_lym` on, and a timeout that covers the release gate. The example says to keep the prime free of untracked files. The text says that an action's script passes as the operator, so a script whose tracked code agents change, and that the operator does not trust with their own rights, gets `operator_release`. It tells a script's author to call no lym verb that waits for the prime's parent lock or the land lock.
- Review: D4: the clean wait, the prime lock, the pull and the push wait each have a limit of 10 minutes, and a failure names the step that ran out.
- Review: D4, D10: on Windows the runner holds its named job and the stop verb ends that job; the verb refuses on a machine other than the entry's.
- Review: Constraints: the wait reason of hibernate and of a hub pause names the action while its runner holds the land lock.
- Review: Constraints: the dobby and the runner ignore a field of the run record they do not know and take a missing one as unset.
- Review: D11: `docs/overview.md` and the config template say when to use `landing.deploy` and when an action.
- Review: D6, D2: the overview's autonomy block is the rendered table, with the row `set-action-script` and the wider texts of `release-draft` and `note-remove-merge`.
- Review: D1: `contracts/specs/board-entry-types-spec.md` says what an action is for and that no type of note becomes one.

## PATTERN changes

- `PATTERN-action-scripts` — adds: Running a script for a board action: only the detached runner of `internal/actionengine` (new), under the land lock, then the parent lock; it writes its own run record alone, and the prime's dobby settles the entry; only the operator writes the script config.
- `PATTERN-dobby-runs` — changes: Starting or holding a board task's run or an action: only its parent's dobby, started with its orch bar `lym adopt --no-orch`; front tasks only via `fronttask`; an adopt holds the hub until its check is green.
- `PATTERN-landing` — changes: Landing or deciding a pull request: only in Finalize under `internal/parentlock`'s lock, never a task an open action holds, decided by landingshed's one resolver; a PR review ends only on the operator's word.

## Notes for the plan writer

- The nearest models: `internal/gatecli/detachfront.go` for the detached runner and its run directory, `RunDeploy` in `internal/battencli/land.go` for the command, and `refuseAgentTrustedLoginsWrite` in `internal/configcli/hubwide.go` for the config guard.
  That function is called only for `--set` and `--unset`, so the editor path needs a call of its own.
- `verifyrun.RunTied` ties the script to the runner on Linux, and `verifyrun.Run` does not; elsewhere only the runner's named job does.
- An unknown kind falls into the note path of the handles and is left out by `entrySections` in the README, so both need the new kind named.
- The dobby's start conditions and the settling are pure decisions over read facts; `internal/dobbyengine/loop.go` is close to the file-length limit, so they belong in files of their own.
- `internal/boardengine/store.go`, `internal/boardengine/render.go` and `internal/landingshed/finalize.go` are over the file-length limit and may only shrink.
- `Store.SetStatus` and the replay in `internal/boardengine/replay.go` validate the whole entry, so the checks of `script` and `holds` must compare with the stored entry.
- `Waiter.Paused` in `internal/parentlock` already ends an acquire on a pause.
- `landPrefix` in `internal/landingshed/finalize_batch.go` already asks again whether each member stands, so the hold can join that check.
