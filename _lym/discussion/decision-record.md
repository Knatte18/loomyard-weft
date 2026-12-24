## Goal

An action holds named tasks before they land, and the docs of actions as a whole

Takes: The kind and its rules from action-entry-kind, the start and the settling from action-runner, and lym action stop and replaces_lym from action-stop-and-report, which the docs describe. internal/landingshed reads no board itself and may not import internal/boardengine: the holds reach it as one more seam in its Deps, wired in internal/loomcli/landingdeps.go. A run that waits in Finalize counts as holding a run place today, so the held run is taken out of the count in internal/battencli/dobbyreads.go. A long wait can open a row-overrun stall today, so the hold joins DeclaredWait in internal/battencli/dobbynotice.go. internal/landingshed/finalize.go may only shrink.
Delivers: D7: whole, with the entry field holds and the refusal of that field on every other kind that D1 names. D2: the key holds_landings. D3: the edge from a held task to the action that holds it in the board's cycle check, and with it the refusal of a front task that waits on an action through a held task. D6: the return to draft after another session's change of holds. D9: what earlier parts left, which is held tasks marked as held on the row, and the refusal of a change of holds on a running and on a done action. D11: the docs on when to use landing.deploy and when an action. The failed line of D8 names the held tasks too, through the board's reading of what waits on an action. The docs of the whole feature in docs/overview.md, with lym's own deploy as the worked example.
Exports: The board's reading of the actions that hold a task, called by the Finalize seam in internal/loomcli and by the place count and the declared wait in internal/battencli. The field holds, read by that reading, the README and the hub view. The key holds_landings, read by the board's check of a write to holds.

## Scope

The part changes these packages:

- internal/boardengine (about 480 changed lines)
- internal/landingshed (about 450 changed lines)
- internal/loomcli (about 130 changed lines)
- internal/battencli (about 110 changed lines)
- internal/actionconfig (about 30 changed lines)
- internal/boardcli (about 20 changed lines)
- internal/hubview (about 20 changed lines)
- internal/parentlock (about 10 changed lines)
- internal/testkit/mergekit (about 10 changed lines)
- internal/testkit/envkit (about 10 changed lines)
- docs (about 150 changed lines)
- pattern (about 20 changed lines)

## Decisions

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

### D11 — `landing.deploy` stays

Decision: `landing.deploy` and `landing.deploy_branches` keep their meaning and their code.
Their docs say when to use which: `landing.deploy` for a command after every landing, an action for a script at one chosen moment.

Rationale: the two answer different needs, and `lym adopt root` also runs `landing.deploy` to bring an older lym up to the prime's head.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F4 (class decision, severity LOW, open in rounds 1)
  - absent-board-reads-as-no-hold (class design, severity MEDIUM, open in rounds 1)
  - batch-hold-checks-untested (class scope, severity MEDIUM, open in rounds 1)
  - status-spec-lacks-held-landing-wait (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D3: a pure decision over read facts starts an action only when every condition holds, and never two at once; a `depends_on` or `holds` write that closes a cycle is refused, also through a project's members and through a front task that waits on an action; a `depends_on` write that names an entry under an open beam is refused with the outermost open beam named. Tier0.
- D6: an orch session's release of an `operator_release` script is refused; the operator's is accepted; an orch's later change of `script`, `depends_on` or `holds` makes it a draft, and a prune does not. An orch's later release clears the operator's stamp, and a stamp that names another script than the entry's starts nothing and makes the entry a draft. Tier0 rows.
- D7: a held run at `Finalize` joins no queue and no batch, lands once the action is done, and is stopped by a hold written while it waited for the parent lock; an unreadable board holds it; it takes no run place. In the existing flows of `internal/landingshed` and the dobby's slot table. The board refuses a front task in `holds`, and any addition for a script without `holds_landings`. A held task that is renamed stays held. Tier0 rows.
- D9: a running action refuses removal, rename and a change of `script`, `depends_on` or `holds`, and a done action refuses a change of those three fields. The prune by the `Land` row of a task the action waited on succeeds while the action runs. Prune keeps a done action for 7 days and then drops it, with its dependents still ready. The rendered README and the hub view list it under `Actions`.
- D11: the existing `landing.deploy` tests pass unchanged.
- Review: D2, D4, D6, D7: `docs/overview.md` describes the module, its config, who releases, what waits while a script runs, the hold and its bounds, and the rule that every machine and driver is updated first. Its worked example is lym's own deploy: `./update-plugins.sh` with `operator_release`, `holds_landings` and `replaces_lym` on, and a timeout that covers the release gate. The example says to keep the prime free of untracked files. The text says that an action's script passes as the operator, so a script whose tracked code agents change, and that the operator does not trust with their own rights, gets `operator_release`. It tells a script's author to call no lym verb that waits for the prime's parent lock or the land lock.
- Review: D11: `docs/overview.md` and the config template say when to use `landing.deploy` and when an action.

## PATTERN changes

- `PATTERN-landing` — changes: Landing or deciding a pull request: only in Finalize under `internal/parentlock`'s lock, never a task an open action holds, decided by landingshed's one resolver; a PR review ends only on the operator's word.

## Rulings

<!-- lym:ruling arbiter-r1-6f2915 -->
- Ruled by arbiter on 2026-12-24, on finding F4, at round 1 at Code-Bouncer of run action-landing-holds: Keep the code: a change of an action's script to one without holds_landings stays refused while the action lists any held task, since D2's key governs which script may hold a landing; D7's "Slugs already on the list are not checked again" covers the held slugs, not the new script.
<!-- /lym:ruling arbiter-r1-6f2915 -->
