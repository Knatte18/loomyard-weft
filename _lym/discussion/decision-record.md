## Goal

The board entry kind action, its operator-only script config and its release rules

Takes: Today's kinds task, note and project in internal/boardengine, and the hub-wide config modules of internal/configreg. The config module action lives in a leaf package of its own, internal/actionconfig (new), so that internal/boardengine can read the script names without importing the runner. internal/boardengine/store.go, internal/boardengine/render.go and internal/boardcli/cli.go may not grow, so new code goes into files of its own.
Delivers: D1: whole, but for the field holds, which action-landing-holds adds together with everything that reads it. The guards on the status running are built here over the stored status, although action-runner is the first to write it. D2: the module, its guard on --set, --unset and the editor, and the row set-action-script, with the keys command, timeout_min and operator_release. The key replaces_lym comes with action-stop-and-report and the key holds_landings with action-landing-holds, each with the code that reads it. D6: the release guard, the operator's stamp with its script name, its renewal at every release, and the return to draft after another session's change of script or depends_on. The dobby's check of the stamp at a start comes with action-runner, and the same rule for a change of holds with action-landing-holds. D12: whole. Of D9, which action-landing-holds completes: the section Actions in the README, the hub view and the static board page, outside every project, with handle, title, script, what the action waits for, what waits for it and status; the layer Action in lym board list, weighed as a task in another entry's layer; release and removal in the hub view; the refusal of removal, of rename and of a change of script or depends_on while the action is running, and of a change of those two fields once it is done, with slugs the board strips or rewrites by itself let through. Of D3, the rules on a write of depends_on: a write that adds an entry under an open beam is refused with the outermost open beam named, the board's own rewrites excepted, and the cycle check counts every action that is not done as waiting for every front task of the prime that is not done or abandoned, for that check alone. Until action-runner lands, a released action waits and nothing starts it.
Exports: The config loader of internal/actionconfig, called by the script check and the release guard in internal/boardengine and registered in internal/configreg. The entry field script and the operator's stamp, read by the release guard, the listing and the hub view in this part. The board's reading of what waits on an action, called by the README, the hub view and the static page in this part.

## Scope

The part changes these packages:

- internal/boardengine (about 1130 changed lines)
- internal/actionconfig (about 210 changed lines)
- internal/configcli (about 130 changed lines)
- internal/hubview (about 120 changed lines)
- internal/boardcli (about 90 changed lines)
- internal/stopclass (about 50 changed lines)
- internal/configreg (about 10 changed lines)
- cmd/lym (about 10 changed lines)
- internal/heddleengine (about 10 changed lines)
- contracts/specs (about 20 changed lines)
- docs (about 60 changed lines)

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - empty-status-withdraws-release (class design, severity MEDIUM, open in rounds 1)
  - replay-lock-refuses-own-wait-strip (class design, severity MEDIUM, open in rounds 1)
  - run-agent-can-rename-action (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: the board accepts an action with a configured script, gives it handle `A1`, and refuses an unknown script, each field of another kind, a kind change either way, a type label that begins with `a`, and a creation or change by a run's agent. A `done` by hand is refused, and so is every status write on a running action. An entry whose script has left the config still takes other writes. Tier0, in the board's existing tables.
- D2: a write of the `action` module is refused from an orch session and a run's session, on `--set`, `--unset` and the editor path, and accepted with no strand name; a script with no command or a timeout below 1 fails the config check. Rows in the existing config tables.
- Review: D12: both glossary files carry the lines.
- Review: D6, D2: the overview's autonomy block is the rendered table, with the row `set-action-script` and the wider texts of `release-draft` and `note-remove-merge`.
- Review: D1: `contracts/specs/board-entry-types-spec.md` says what an action is for and that no type of note becomes one.
