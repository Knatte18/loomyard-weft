## Goal

A task worktree takes its account row when batten or adopt makes it, and its teardown drops the row

Takes: account-rows-at-launch's row resolution and removal steps; project-chain-settings' board-chain lookup, so an entry's own value reaches the row; battencli.PickWorktreeAccount (accountpick.go) and its callers battencli/wire.go and adoptcli/deps.go and foreground.go; the pair teardown's removal (pairteardown/teardown.go removeThrough).
Delivers: D5's creation side: where batten and adopt make a task worktree they resolve beam.account through D2's lookup and write the worktree's row, whatever the number of listed accounts, replacing battencli.PickWorktreeAccount (removed); an unregistered number, a missing directory or login, or a beam.account on an absent beam stops the run's Worktree-Create row with the ways forward instead of a Warn log; a rebuild of an existing pair keeps its row; a new worktree writes a fresh row from the entry's current value over a row its slug still holds; the pair's teardown drops its row. The added entry 'A worktree's account is machine-local and resolved anew on takeover': adopt on the machine that takes a worktree over resolves the entry's value afresh among that machine's registered numbers.
Exports: Nothing other parts read.

## Scope

The part changes these packages:

- internal/battencli (about 220 changed lines)
- internal/adoptcli (about 80 changed lines)
- internal/pairteardown (about 100 changed lines)

## Decisions

### D5 — A task worktree takes its account when it is made

Decision:
Where batten and adopt make a task worktree, they resolve `beam.account` for the task through D2's lookup and write the worktree's row in the hub's account file.
The rows live under a new key of that file, `rows` (new), each holding the resolved value, `default`, `<n>` or `auto`, and the account the worktree runs under:
the same for a fixed value, and for `auto` the account D8 picks.
The old `worktrees` map is left as it is and no longer read, so an older build's account file still decodes;
an older build refuses the new `claude.registered_accounts` key in the machine file, since its template lacks it (`internal/configengine/layers.go`, `ValidateMachine`).
A rebuild of an existing pair keeps its row.
The pair's teardown, the path that removes a task worktree, drops its row, since the prune of absent worktrees leaves with the old pick (`internal/shuttleengine/claudeengine/accountkeeper.go`, the prune in `PickAccount`).
Worktree creation for a new worktree, as against a rebuild of an existing pair, writes a fresh row from the entry's current value over any row its slug still holds.
`battencli.PickWorktreeAccount` (removed) is replaced by this step, and it runs whatever the number of listed accounts.
A worktree with no row resolves the same way at its next Claude launch and writes the row, so worktrees made before this change move onto it.
A number the hub's `claude.registered_accounts` does not list stops the resolution with an error naming the ways forward:
move off the number, for a task worktree with D10's `set` and for the prime or a beam with `beam.account` in its `beam.yaml`, or register it with `lym config claude --layer machine`.
Every launch also checks a numbered account its row names against the hub's list;
in the prime and a beam the check reads the row D6's resolution leaves.
A fixed row naming a number the list no longer holds refuses the launch with the same ways forward.
An `auto` row naming a number the list no longer holds re-picks per D8 and rewrites the row.
A number whose directory is missing, or holds no login, stops it with an error naming the directory;
at worktree creation that stops the run's Worktree-Create row, and at a launch it refuses the launch.
D6's launch resolution runs the same checks.
On darwin the login check is the directory's existence, since the login lives in the keychain:
today's `loggedIn` counts every darwin account for that reason, pinned by `internal/shuttleengine/claudeengine/accountpick_test.go`.
No path falls back to `default` or to another number.

Rationale: `auto` must choose when the run spawns, and a fixed value must hold for the worktree's life;
a row written once gives both, and the later-launch fill covers worktrees already on disk.

### Added after Discussion (parent, 2026-12-01): Accounts are registered per hub

Decision: The accounts a hub may use are the numbers registered for that hub, in its claude.accounts on the machine layer. auto picks only among the hub's registered accounts, all of them. An entry naming a number the hub has not registered is refused at the board write where the hub is known, and at worktree creation at the latest; it never runs under that account.

Rationale: Operator: on one machine some hubs may use only the team account, account 1, and must have no way to reach account 2, while other hubs register both.

### Added after Discussion (parent, 2026-12-01): Every session shows the account line

Decision: Every Claude session lym launches gets the account status line, whatever account it runs under: a session on default shows 'default: [5h: x%] [7d: y%]' too, also in a hub that registers no accounts at all, and its usage reading is recorded as default's.

Rationale: Operator: the line must always show. Today lym adds it only for a session on a registered account, so a hub with no claude.accounts shows nothing.

### Added after Discussion (parent, 2026-12-01): Old account keys read as absent with a warning

Decision: After this lands, a machine file that still holds the retired claude keys (the old accounts list with names and weights, account_pins) does not refuse a Claude launch: the claude engine reads those keys as absent, launches as if no account were set beyond what the new keys give, and logs a warning naming the exact lym config claude --layer machine --unset command for the retired keys that file holds. Settles F16.

Rationale: A refused launch on every machine until the operator rewrites each machine file would stop the orchs and every run right after a deploy, on Neve and on other machines alike; a warning keeps lym running and still names the way forward.

### Added after Discussion (parent, 2026-12-01): A worktree's account is machine-local and resolved anew on takeover

Decision: Which account runs a worktree is machine-local state and never travels with the hub. When a machine takes a worktree over, it resolves the account again from the entry's value on that machine: auto picks anew among that machine's registered accounts, and a fixed number resolves through that machine's registration of the number. Whether a number names the same login on every machine is out of this task's scope.

Rationale: Operator: the account that runs a worktree belongs to the machine; a worktree started on auto is picked by auto again on the machine that takes it over. How a number on the board maps across machines is not decided yet and is filed as a note.

## Constraints

- `PATTERN-config-layers`: per-task settings are read only through `dobbyengine`'s one lookup; D2 changes the chain it walks, and its `## PATTERN changes` bullet records that.
  The rule "No board field carries a per-task beam setting" is replaced by D1 and D2.
- `PATTERN-config-layers`: the machine layer is never reconciled, so D4's retired keys stay until the operator's `--unset`, and until then they read as absent with a warning.
- `PATTERN-tolerant-records`: the entry record and the account file keep unknown keys; D5's rows take a new key rather than changing the type of `worktrees`.
- `PATTERN-refusal-way-forward`: every refusal D1, D2, D5, D6 and D10 add names its way forward, and a test reaches it;
  that includes the refusal of a number the hub has not registered, in D1's `upsert` and `promote --account`, D5's resolution and D10's `set`, each naming `lym config claude --layer machine`.
- `PATTERN-owner-machine`: a run and its worktree live on the entry's owner machine, so the numbers a run resolves are that machine's.
- `PATTERN-shuttle-provider-seam`: Claude specifics, the directories, `CLAUDE_CONFIG_DIR` and the status line, stay under `internal/shuttleengine/claudeengine`; D9's wait in a run lives in `shuttleengine`'s run loop behind the engine's switch answer.

## Auto-mode assumptions

- D1: a top-level field, with `run_settings` refusing `beam.account`.
- D4: the map from number to windows takes the new key `registered_accounts`, so the old `accounts` can be a retired key.
- D5 and D6: a task resolves once, at creation; orch and beam sessions resolve at each launch.
- D7: the status line records `default` too.
- D11: the README shows own values only.

## Open risks

## Acceptance criteria

- D5: a `tier1` `battencli` test pins that a task worktree under P0 set to `1` gets a row with value `1` and account `1`, that a missing `~/.claude-account1` stops the creation naming that directory, that an entry naming a number the hub does not list stops the creation naming `lym config claude --layer machine`, that a rebuild keeps its row, and that a new worktree under a slug whose old row survives writes its row from the entry's current value.
