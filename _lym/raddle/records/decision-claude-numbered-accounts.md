## Goal

Numbered Claude accounts, claude.registered_accounts, the most-quota-left pick and the account status line

Takes: Today's account model in internal/shuttleengine/claudeengine: the accounts list and account_pins (accountconfig.go, config.go ConfigSpec and RetiredKeys), the account file's worktrees map (accountstore.go), the weighted pick (accountpick.go, accountkeeper.go PickAccount), SwitchAccount (accountswitch.go), the launch account (accountenv.go), the transcript search (transcriptread.go) and RecordStatusLine (accountverbs.go); creel-daemon-idle-cpu's change to claudeengine/sessionname_test.go.
Delivers: D4 whole but the row clause of its transcript search, which account-rows-at-launch moves onto D5's rows: account <n> is ~/.claude-account<n> derived from the number, default is ~/.claude with no CLAUDE_CONFIG_DIR; claude.registered_accounts, a machine-layer map from number to windows; the old accounts and account_pins join RetiredKeys as CategoryMachine and read as absent, with the once-per-process-per-file-and-key-set warning naming lym config claude --layer machine with one --unset per key the file holds (the added entry 'Old account keys read as absent with a warning'); names, config_dir, weights and the pick counters go; the transcript search covers ~/.claude, the listed numbers' directories, the worktree's recorded account and an account.json config_dir of a session launched before this change. D8 whole: the pick replaces today's weighted pick at today's pick sites (the keeper's PickAccount at worktree creation, the launch's pick and SwitchAccount's target), so until account-rows-at-launch lands every worktree picks and switches over the registered numbers as auto does, in today's worktrees map. D13 whole, with D7's last sentence and the added entry 'Every session shows the account line': every launched session gets the status line whatever its account, also in a hub that registers none, and lym claude statusline records readings for default and the listed numbers only; account-rows-at-launch carries the D7 criterion that pins it. lym claude account set takes a listed number in place of a name until account-rows-at-launch gives it D10's values. The added entry 'Accounts are registered per hub' gets its list here: auto picks among the hub's registered numbers, all of them.
Exports: claude.registered_accounts in the claude config spec, which entry-account-field reads on the owner machine; a reader of the registered numbers with each number's directory and login check (darwin: the directory exists); the D8 pick over a candidate set with an excluded account, which account-rows-at-launch calls for auto rows and the switch.

## Scope

The part changes these packages:

- internal/shuttleengine/claudeengine (about 1000 changed lines)
- internal/claudecli (about 60 changed lines)

## Decisions

### D4 — Numbered accounts and `claude.registered_accounts`

Decision:
Account `<n>` is the login in `~/.claude-account<n>`, account `1` included, derived from the number and never configured.
`default` is the login in `~/.claude` run with no `CLAUDE_CONFIG_DIR`.
`claude.registered_accounts` (new) is a map from account number to its `windows`, the per-window used percentage at or above which `auto` passes the account over;
it is a machine-layer key.
The numbers it lists are the hub's registered accounts, since the machine layer is already per hub (`configengine.MachineFile` under the hub's board):
a fixed number must be listed, and `auto` picks among all of them.
The parent's added entries name this list `claude.accounts`; it is `claude.registered_accounts`.
The old `accounts` list, `account_pins`, the account names, `config_dir` and the weights are retired; the pick's counters go with the weights.
The old `accounts` and `account_pins` join the claude spec's `RetiredKeys` as `CategoryMachine`, so `ValidateMachine` admits them with no shape check and no loader reads them (`internal/configengine/layers.go` `ValidateMachine`, `retiredCovering`; `internal/shuttleengine/claudeengine/config.go` `ConfigSpec`).
The layer stack carries an admitted retired key into the resolved document, and the claude config's decode skips a key it has no field for (`internal/configengine/config.go` `load`).
When the machine file holds either key, the claude engine's load logs a warning naming `lym config claude --layer machine` with one `--unset` for each of the two keys the file holds, and the launch goes on.
The warning is logged once per process for each file and key set, so a loader in a poll loop warns once.
`Unset` refuses a key the file lacks and then writes nothing (`internal/yamlengine/layers.go` `RemoveKeys`, `internal/configengine/set.go` `Unset` doc), so the warning never names a key the file does not hold.
The Claude config directories lym searches for a transcript are `~/.claude`, the listed numbers' directories, and the directory of the account a worktree's row names, so a row whose number was later dropped from the list still finds its transcript.
A session launched before this change under an `env.vars` `CLAUDE_CONFIG_DIR` is also searched in the directory its `account.json` records as `config_dir` (`internal/shuttleengine/claudeengine/accountenv.go`, `internal/shuttleengine/claudeengine/transcriptread.go`).

Rationale: the operator ruled numbers per machine and no fixed weights;
the machine layer is never reconciled, so the old keys stay until the operator removes them,
and the new key name lets them read as absent meanwhile, as the parent's added entry "Old account keys read as absent with a warning" rules.

### D8 — `auto` picks the numbered account with the most quota left

Decision:
The candidates are the numbers `claude.registered_accounts` lists whose directory holds a login.
An account blocked by a recorded usage limit, or with a window at or above its threshold before that window's reset, is passed over.
Each remaining account is judged on every window its plan reports, `five_hour` and `seven_day` alike, never on one window alone:
its use is its highest used percentage over its unexpired readings.
So an account whose five-hour window runs high has little quota left even with its seven-day window near empty,
and an account whose plan has no five-hour window is judged on the windows it has.
The pick takes the lowest use; an account with no reading counts as 0, and a tie goes to the lower number.
Every pick but D9's switch, at worktree creation, at a launch and at D10's `set auto`, takes the candidate whose latest block ends first when every candidate is passed over;
only D9's switch, which excludes the launched account, leaves the worktree waiting.
With no candidate at all, resolution stops as D5 says, naming `claude.registered_accounts`.

Rationale: the operator ruled most quota left, unread as unused, no weights, and every window weighed (creel #4302).

### D13 — The status bar's account part

Decision:
The line `claudeengine.Claude.RecordStatusLine` returns for the status bar reads `<account>: [5h: <n>%] [7d: <n>%]`,
for example `account2: [5h: 1%] [7d: 0%]`.
`<account>` is `account<n>` for a numbered account and `default` for the machine's own login.
Each window the reading holds gets one bracket, `5h` for `five_hour` and `7d` for `seven_day`, in that order;
a window with no reading is left out, and a reading with no window shows the account alone.
The percentage keeps today's number formatting.

Rationale: operator decision (creel #4300).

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

- None.

## Acceptance criteria

- D4: a `tier0` `claudeengine` test pins that a launch with the old `accounts` list and `account_pins` in the machine layer proceeds as if neither were set and logs a warning naming `lym config claude --layer machine --unset accounts --unset account_pins`, that a file holding the old list alone names `--unset accounts` alone, that `lym config claude --layer machine --set` of `registered_accounts` succeeds while the old keys remain, and that the transcript search covers `~/.claude` and a listed `~/.claude-account2`.
- D8: a `tier0` `claudeengine` test pins the pick: account 2 at five-hour 85% and seven-day 5% loses to account 1 with no five-hour window and seven-day 40%; an unread account counts as unused; a tie goes to the lower number; a blocked or over-threshold account is passed over; with all passed over the earliest block end is taken, at worktree creation and at a launch pick alike.
- D13: a `tier0` `claudeengine` test pins the status bar line: `account2: [5h: 1%] [7d: 0%]`, `default: [5h: 3%]` with one window, and `account1` with none.
