## Goal

beam.account as a per-task setting, per-worktree account rows applied at every Claude launch, and lym claude account set and show

Takes: claude-numbered-accounts' registered-number reader, login check and D8 pick; today's worktree chain, hubgeom.TaskSettingChain, and dobbyengine's lookups in tasksetting.go, which project-chain-settings later rebuilds on the board's project chain; hubgeom.EngineWorktree and the shuttleengine.Worktree struct (internal/shuttleengine/worktree.go).
Delivers: D3 whole: beam.account joins beamsetting.TaskKeys with template value default, the prime's and each beam's beam.yaml carry it, the hub's default beam.yaml refuses it through DefaultDenied, checkTaskSetting takes default, auto or a positive integer (YAML integer or text) as text, and dobbyengine.LookupAccount reads it skipping a task's own worktree files, so until project-chain-settings lands a task's value comes from the beams above it and the prime's beam.yaml. D7 whole but its last sentence (claude-numbered-accounts): EngineWorktree fills the Worktree with the resolved beam.account and the place that set it, claudeengine never reads the board, only a launch writes a row or picks, default unsets CLAUDE_CONFIG_DIR and an env.vars CLAUDE_CONFIG_DIR no longer reaches a launch, <n> exports the expanded ~/.claude-account<n>, account.json records default or the number and a non-numeric recorded account reads as none. D5's account-file and launch side: the new rows key holding value and account, the worktrees map left and unread, a launch with no row resolving and writing it, every launch checking its row's number against the hub's list (fixed row on a dropped number refused naming lym claude account set and lym config claude --layer machine, auto row on a dropped number re-picked), a missing directory or login refusing the launch naming the directory (darwin: existence), no fallback; the keeper's PickAccount resolves the value and writes the row in place of today's pick, so today's creation call writes rows until account-at-worktree-create replaces that call; the transcript search reads the row's account (D4's row clause). D6 whole, replacing the beams pin. D9's engine side: SwitchAccount records the block for every account and switches only an auto row, to D8's pick excluding the launched account, with no fallback. D10 whole. The added entries 'Accounts are registered per hub' (the refusal at launch) and 'A worktree's account is machine-local' (rows stay in the hub's machine-local account directory, never in the hub's records).
Exports: shuttleengine.Worktree's resolved account value and its source; the row resolution step (resolve, check registration and login, pick for auto, write the row) and the row removal that account-at-worktree-create calls at worktree creation and teardown; dobbyengine.LookupAccount, whose chain project-chain-settings rebuilds; the false switch answer for a fixed row, on which usage-limit-wait holds the run.

## Scope

The part changes these packages:

- internal/shuttleengine/claudeengine (about 1050 changed lines)
- internal/claudecli (about 80 changed lines)
- internal/shuttleengine (about 40 changed lines)
- internal/hubgeom (about 140 changed lines)
- internal/dobbyengine (about 200 changed lines)
- internal/beamsetting (about 20 changed lines)

## Decisions

### D3 — `beam.account` is a per-task beam setting

Decision:
`beam.account` joins `beamsetting`'s per-task keys, with template value `default`.
The prime's and each beam's `beam.yaml` carry it like `beam.autonomy`;
the hub's default `beam.yaml` refuses it through `DefaultDenied`, as it refuses the other per-task keys.
`checkTaskSetting` takes `default`, `auto` or a positive integer, a YAML integer or text, and answers it as text.
A task's worktree files are no place for it: D2 reads a task's `beam.account` from its entry alone.
`dobbyengine` gains `dobbyengine.LookupAccount` (new) over the same lookup.

Rationale: P0 has no entry, so the prime's `beam.yaml` is where P0's value lives;
one more per-task key keeps the keys, their values and their checks in one table.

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

### D6 — An orch or beam session runs under its own project's value

Decision:
Each launch of a Claude session in the prime or a beam worktree resolves `beam.account` for that worktree's own project through D2's lookup:
P0 for the prime, the beam's chain for a beam.
The resolution runs D5's registration and login checks, so a number the hub does not list, or one with no login, refuses the launch with D5's ways forward.
A fixed value rewrites the worktree's row when it differs.
An `auto` value keeps the row's current account while that row already says `auto` and the hub lists that account, and picks per D8 otherwise.
This replaces the beams pin.

Rationale: an orch session lives across many launches, so it follows its project's value as the operator sets it,
while an `auto` orch moves only at a usage limit or when the hub drops its account, as a task worktree does.

### D7 — How the value reaches a launch, and what the launch does

Decision:
`claudeengine` never reads the board.
`hubgeom.EngineWorktree` fills the `shuttleengine.Worktree` it builds with the worktree's resolved `beam.account` and the place that set it, through D2's lookup;
D5's fill, D6 and D10's `show` read them from there.
Only a launch writes a row or runs a pick; a resume probe and a transcript read only read the row, and degrade as today when it is missing.
A launch on `default` removes `CLAUDE_CONFIG_DIR`, as the default account's launch does today;
an `env.vars` `CLAUDE_CONFIG_DIR` no longer reaches a Claude launch.
A launch on `<n>` exports `CLAUDE_CONFIG_DIR=~/.claude-account<n>`, expanded.
Every launch records its account in the run's `account.json` as today, by value: `default` or the number.
A recorded account that is neither `default` nor a positive number, such as a name an `account.json` written before this change holds, reads as no recorded account, so D9 records no block;
a fixed row waits, and an `auto` row's switch takes the row's account as the launched account and excludes it.
lym's status line runs on every account, and `lym claude statusline` records a reading for `default` and the listed numbers only.

Rationale: `hubgeom` already imports `claudeengine`, so the engine cannot import the lookup without a cycle;
handing the value through the worktree keeps the provider seam.
Readings for every account give `auto` and the note `account-quota-in-overview` what they read.

### D9 — A fixed account waits; only `auto` switches

Decision:
`claudeengine.Claude.SwitchAccount` records the block on the launched account as today, for every account.
It switches only a worktree whose row says `auto`, to D8's pick excluding the launched account, with no fallback;
it rewrites the row's account, keeps `auto`, and the run relaunches as today.
A worktree whose row is fixed, or missing, or `auto` with no candidate left, does not switch and waits.
In a run, the wait holds the usage-limited turn end without counting or re-sending it as an API error until the limit's reset,
or `usageLimitFallback` after it when the limit states none,
and then re-sends the turn once; another limit starts another wait.
The start path waits too: a usage-limited skill-load turn whose switch answers false is held without counting until the same capped reset,
and then the load turn is sent again (`internal/shuttleengine/accountrelaunch.go`, `switchAtLoadLimit`; `internal/shuttleengine/loadturn.go`).
The run's deadline does not end it during the wait.
The run records each usage-limit wait where its caller can read it, as the hub's pause record gives the tackler its paused time.
A caller that bounds a run by a deadline of its own extends that deadline by the usage-limit wait,
as sheddriver's tackler already extends it by paused time (`internal/sheddriver/tackler.go`, `concludeWait`, `extendDeadlineByPausedTime`),
and does so before every check that stops the strand on its deadline, the tackler's marker check on re-entry included.
The callers that bound a shuttle run so are sheddriver's tackler, shedarbiter's arbiter, dobby's describe and tidy strands, and the gate fixer's await
(`internal/sheddriver/tackler.go`, `internal/shedarbiter/call.go`, `internal/dobbyengine/describe.go`, `internal/dobbyengine/tidy.go`, `internal/gatefixer/await.go`).
Bound: the wait ends at the limit's stated reset or `usageLimitFallback` after the limit, whichever applies,
but never later than the longest window's length, seven days, after the limit was read;
a stop or pause of the run still ends it.
The wait applies that cap itself, since the stated reset is parsed with no cap and a dated clause may resolve into the next year (`internal/shuttleengine/claudeengine/usagelimit.go`, `usageLimitResetsAt`).
The orch watcher keeps its own usage-limit wait.
A fixed row changes only through two deliberate setting changes:
D6's resolution of a changed project value, which the operator, the hub orch or a beam's orch within its beam makes, and D10's `set`.
Limit handling, retry and fallback never change it.

Rationale: the operator ruled a fixed account a hard rule that waits for its reset, since a project's data may be bound to one account;
today a run whose limit gets no switch re-sends the turn as an API error after a 30-second backoff and ends as `OutcomeAPIError` once its retries are spent
(`internal/shuttleengine/apierrorretry.go`, `retryAPIError`), so the wait is new.

### D10 — `lym claude account set` and `show`

Decision:
`lym claude account set <value>` takes `default`, `auto` or a number, checks a number as D5 does,
refusing one the hub's `claude.registered_accounts` does not list with the same way forward,
and writes the task worktree's row: the value, and for `auto` D8's pick.
It refuses in the prime and in a beam worktree, naming the project's value, `beam.account` in that worktree's `beam.yaml`, since D6 rewrites those rows at each launch.
It refuses a session whose strand name carries a slug, naming the way forward:
the operator or the hub orch runs `lym claude account set <value>` in the task's worktree, for example with `env -C <worktree>`.
The refusal reads `LYM_STRAND_NAME` and stops a mistaken call from a run's agent;
an agent that unsets the variable can still move its task worktree, and only among the hub's registered numbers, since `set` refuses an unregistered one.
A running session keeps its account until its next launch, which copies its transcript into the new account's directory as a switch does today.
`lym claude account show` prints the worktree's row, the place that set its value, and per listed number its windows, block and readings.

Rationale: the board decides at spawn; `set` stays the operator's one move for a task worktree that already exists.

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

- D3: a `tier0` test pins that `beam.account` takes `default`, `auto`, `3` and `"3"`, refuses `0` and `x`, that the hub's default `beam.yaml` refuses it, and that a task's local `beam.yaml` setting it does not change the task's resolved value.
- D5: a `tier0` `claudeengine` test pins that a launch in a worktree with no row, beside an old `worktrees` entry, resolves its value and writes the row, that a transcript read with no row writes nothing, that a launch whose fixed row names `2` after `2` is dropped from the list is refused naming `lym claude account set` and `lym config claude --layer machine`, and that a launch on an `auto` row on a dropped number re-picks a listed one.
- D6: a `tier0` `claudeengine` test pins that a prime launch rewrites a fixed row to the project's new value, keeps an `auto` row's account, re-picks for an `auto` row on a dropped number, and is refused for a number the hub does not list, naming `beam.account` and `lym config claude --layer machine`.
- D7: a `tier0` test pins that a `default` launch line unsets `CLAUDE_CONFIG_DIR` even with `env.vars` setting it, that `2` exports the expanded `~/.claude-account2`, and that `lym claude statusline` records readings for `default` and a listed `2`.
- D9: a `tier0` `claudeengine` test pins that `SwitchAccount` on a fixed row records the block, writes no row and reports false, and on an `auto` row moves to the best other number and reports true.
- D10: a `tier0` `claudeengine` test pins that `set` writes a task worktree's row, refuses in the prime and in a beam worktree naming `beam.account`, refuses a session whose strand name carries a slug naming the `env -C <worktree>` route, refuses a number with no login naming its directory, refuses `set 3` on a hub listing only `1` and `2` naming `lym config claude --layer machine`, and that the next launch after `set` copies the transcript into the new account's directory.
