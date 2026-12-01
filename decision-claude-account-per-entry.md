# Decision record — a board entry names the Claude account its run uses

## Goal

The board decides which Claude account each run uses.
Every task, note and plain project carries an `account` value of `default`, a positive number or `auto`,
inherited through the board's project tree up to the root, P0, whose value is the prime's.
A fixed value, `default` or a number, binds a worktree to one account for its life and waits out a usage limit;
only `auto` picks by quota and switches at a usage limit.
The per-task beam settings move onto the same project-chain lookup, so a plain project can set them for its members.

## Scope

In:

- The entry field `account`, its validation, its setting through `lym board upsert` and `lym board promote`, and its board column.
- Per-task beam settings, `beam.account` among them, carried by a plain project's entry and read up the board's project chain.
- Numbered account directories, the new key `claude.registered_accounts`, and the retirement of the old `claude.accounts` list, `claude.account_pins`, the names and the weights.
- Resolving the account when a task worktree is made and when an orch or beam session launches, and applying it at every Claude launch.
- The `auto` pick by most quota left, and the usage-limit rule: a fixed account waits for its reset, `auto` switches.
- `lym claude account set` and `show` on the new values, the status bar's account part, and the docs and glossary line.

Out:

- Showing each account's quota windows in the overview: the note `account-quota-in-overview` owns it.
- Any change to which branch a task lands on: `hubgeom.ParentOf` keeps deciding the landing parent.

## Decisions

### D1 — The entry's `account` field

Decision:
`boardengine.Task` gains `account`, stored as text, empty meaning unset.
A task, a note and a plain project may carry it, and a note's value stays on promotion.
A beam project refuses it, naming `lym config beam --set account=<value>` in the beam's worktree, since a beam's value lives in its `beam.yaml` (D3).
The beam verb that sets a project's beam flag refuses a project holding `account` or `run_settings`,
naming the way forward: clear them with `lym board upsert`, make the beam, then set them in the beam's `beam.yaml`.
A value is `default`, `auto` or a positive integer in decimal, given as text or a JSON number and stored as text;
anything else is refused, naming the three forms.
When the writing machine is the entry's owner machine, `lym board upsert` and `lym board promote --account` refuse a number the hub's `claude.registered_accounts` does not list there,
naming the way forward: name a registered number, `default` or `auto`, or register the number with `lym config claude --layer machine`.
A write from another machine leaves the check to D5 at worktree creation on the owner machine, since the owner's list is the one a run resolves against.
`lym board upsert` takes `account` like `profile`, and `lym board promote` takes `--account`;
both pass the caller check of `run_settings` and `profile`, `refuseRunSettingsCaller`:
the operator, the hub orch, or a beam's orch inside its own beam.
That check reads `LYM_STRAND_NAME` and stops a mistaken write from a run's agent;
an agent that unsets the variable can still change the value, though never past D5's registration check, which stops an unregistered number before it runs.
It is no scope change under the run lock, and it joins the replay merge's field table beside `profile`.
A change on an entry whose run is at or past Worktree-Create returns a notice that the worktree keeps its account
and that `lym claude account set` in the pair moves it (D10).
An entry's `run_settings`, and a run profile's settings, refuse `beam.account`, naming the `account` field,
so an entry holds its account in one place.

Rationale: the operator chose an entry field set like `profile`; one place per entry keeps the lookup unambiguous.

### D2 — One lookup up the board's project chain

Decision:
`hubgeom.TaskSettingChain` builds the chain from the board's project links instead of from `hubgeom.ParentOf`.
The chain is a list of places, nearest first:
the entry itself, then its project, then that project's project, up to the root, and then P0, the prime.
A place is read as follows:

- A task with a worktree on this machine reads that worktree's own files first, as today through `configengine.TopLevelValue`, for every per-task key but `beam.account`.
- A task, note or plain project then reads its entry's own values: `run_settings` `beam.<key>` for a per-task beam key, the `account` field for `beam.account`.
- A beam, open or done, reads its worktree's own files when the worktree is on this machine, and is passed over otherwise; its entry's values are never read.
  For `beam.account` alone, a beam whose worktree is not on this machine stops the resolution with an error naming the beam,
  whose way forward is to set `account` on the task's own entry or to make the beam's worktree on this machine.
  The stop applies where a value is applied, at worktree creation and at a launch;
  a read-only engine build (D7) and D11's `--text` show the value as unresolved, naming the beam, and go on.
- P0 reads the prime's worktree files.
- The template decides when no place sets the key.

A slug the board does not hold, such as an adopted worktree with no entry, keeps today's walk through `hubgeom.ParentOf`.
A loop among project links ends the walk at P0.
A task moved to another project after its worktree exists reads its settings from the new project's chain, while `hubgeom.ParentOf` still lands it on its recorded parent.
`dobbyengine.LookupPlanAhead` loses its separate `run_settings` read, since the task's entry is now the chain's first place.
The chain is built from one read of the board per chain, never one per key.
A plain project's entry may now carry `run_settings`, holding only the per-task beam keys that `beamsetting.TaskKeys` names;
any other module or key on a project is refused, naming the per-task keys.
Every per-task key keeps its values and its check, `checkTaskSetting`, wherever the value is read from.

Rationale: the operator's decision makes the project tree the one inheritance;
today's worktree chain is the part of it whose projects have worktrees, so callers keep one lookup and one chain builder.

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

### D11 — The board shows each entry's account

Decision:
The board's README gains an `account` column holding each task's, note's and plain project's own value,
the root row's prime value and each beam's own value under `hubgeom.BeamModes`'s rule, a beam whose worktree is not on the rendering machine showing none.
`lym board list --text` shows the value D2's lookup resolves for each entry, marked as inherited when it comes from a place above,
and adds, for a task whose worktree on this machine has a row, the account the row runs under whenever it differs from the resolved value or the row says `auto`.

Rationale: the operator asked to see which account a run uses; the committed README holds only values that do not depend on the rendering machine beyond today's beam rule.

### D12 — Docs and the glossary

Decision:
`docs/reference/claude-accounts.md` is rewritten for numbered directories, the values, inheritance, `auto` and the limit rule.
The README's board fields name `account`, and `PATTERN-config-layers`'s background describes the project chain.
The glossary gains this line:

```markdown
- **account**: one Claude login on a machine: `default`, the login in `~/.claude`, or a number `<n>`, the login in `~/.claude-account<n>`; a board entry names one, or `auto`. Never: profile, plan.
```

Rationale: the design adds the term and changes where per-task settings live.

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

- D1: a `tier0` `boardcli` test pins that `upsert` and `promote --account` store `default`, `auto` and `2`, refuse `0`, `-1`, `two` and a value on a beam project with their ways forward, refuse `3` from the owner machine of a hub listing only `1` and `2` naming its ways forward and accept it from another machine, refuse `beam.account` in `run_settings` and in a run profile's settings naming the `account` field, and refuse a change from a task's non-orch session through either verb.
- D1: a `tier0` test pins that a change of `account` on an entry at Worktree-Create returns the notice naming `lym claude account set`, that a note's value survives promotion, and that setting the beam flag on a project holding `account` is refused.
- D1: a `tier0` `boardengine` test pins that the replay merge keeps `account` across a concurrent write.
- D2: a `tier1` `hubgeom` test pins the chain for a task under a plain project under a beam under P0, a done beam, a slug the board lacks, and a project loop, and for a beam absent on this machine the pass-over for `beam.autonomy` and the refusal naming the beam for `beam.account`.
- D2: a `tier0` `dobbyengine` test pins that a plain project's `run_settings` `beam.autonomy` reaches its member task, that a nearer place wins, that a task's worktree file wins over its entry for `beam.autonomy`, that `beam.plan_ahead` on an entry is read with no worktree, and that a task moved to another plain project reads that project's value.
- D2: a `tier0` `boardcli` test pins that a plain project's `run_settings` takes a per-task beam key and refuses any other key.
- D3: a `tier0` test pins that `beam.account` takes `default`, `auto`, `3` and `"3"`, refuses `0` and `x`, that the hub's default `beam.yaml` refuses it, and that a task's local `beam.yaml` setting it does not change the task's resolved value.
- D4: a `tier0` `claudeengine` test pins that a launch with the old `accounts` list and `account_pins` in the machine layer proceeds as if neither were set and logs a warning naming `lym config claude --layer machine --unset accounts --unset account_pins`, that a file holding the old list alone names `--unset accounts` alone, that `lym config claude --layer machine --set` of `registered_accounts` succeeds while the old keys remain, and that the transcript search covers `~/.claude` and a listed `~/.claude-account2`.
- D5: a `tier1` `battencli` test pins that a task worktree under P0 set to `1` gets a row with value `1` and account `1`, that a missing `~/.claude-account1` stops the creation naming that directory, that an entry naming a number the hub does not list stops the creation naming `lym config claude --layer machine`, that a rebuild keeps its row, and that a new worktree under a slug whose old row survives writes its row from the entry's current value.
- D5: a `tier0` `claudeengine` test pins that a launch in a worktree with no row, beside an old `worktrees` entry, resolves its value and writes the row, that a transcript read with no row writes nothing, that a launch whose fixed row names `2` after `2` is dropped from the list is refused naming `lym claude account set` and `lym config claude --layer machine`, and that a launch on an `auto` row on a dropped number re-picks a listed one.
- D6: a `tier0` `claudeengine` test pins that a prime launch rewrites a fixed row to the project's new value, keeps an `auto` row's account, re-picks for an `auto` row on a dropped number, and is refused for a number the hub does not list, naming `beam.account` and `lym config claude --layer machine`.
- D7: a `tier0` test pins that a `default` launch line unsets `CLAUDE_CONFIG_DIR` even with `env.vars` setting it, that `2` exports the expanded `~/.claude-account2`, and that `lym claude statusline` records readings for `default` and a listed `2`.
- D8: a `tier0` `claudeengine` test pins the pick: account 2 at five-hour 85% and seven-day 5% loses to account 1 with no five-hour window and seven-day 40%; an unread account counts as unused; a tie goes to the lower number; a blocked or over-threshold account is passed over; with all passed over the earliest block end is taken, at worktree creation and at a launch pick alike.
- D9: a `tier0` `claudeengine` test pins that `SwitchAccount` on a fixed row records the block, writes no row and reports false, and on an `auto` row moves to the best other number and reports true.
- D9: a `tier0` `shuttleengine` test with a fake clock pins that a run on a fixed account at a usage limit neither counts nor re-sends the turn before the reset, re-sends it once after the reset, and does not end as `OutcomeAPIError`;
  that a limit whose stated reset is a year out re-sends the turn seven days after the limit;
  that a fixed-account run whose load turn ends on a usage limit is neither counted nor failed before the reset, and is sent again after it;
  that a run whose deadline passes during the wait does not end;
  and that a stop during the wait ends the run.
- D9: `tier0` tests in `sheddriver`, `shedarbiter`, `dobbyengine` and `gatefixer` pin that a tackler, an arbiter, a describe or tidy strand, and a gate fixer whose run waits on a fixed account's usage limit past its own deadline is neither stopped nor handed back before the reset, in the wait, on a re-entry or at a later tick.
- D10: a `tier0` `claudeengine` test pins that `set` writes a task worktree's row, refuses in the prime and in a beam worktree naming `beam.account`, refuses a session whose strand name carries a slug naming the `env -C <worktree>` route, refuses a number with no login naming its directory, refuses `set 3` on a hub listing only `1` and `2` naming `lym config claude --layer machine`, and that the next launch after `set` copies the transcript into the new account's directory.
- D11: a `tier0` `boardengine` render test pins the README column's own values and root value, and that `--text` marks an inherited value, shows an `auto` row's account, and shows the row's account for a fixed entry changed after its row was written.
- D13: a `tier0` `claudeengine` test pins the status bar line: `account2: [5h: 1%] [7d: 0%]`, `default: [5h: 3%]` with one window, and `account1` with none.
- Review: D12: `docs/reference/claude-accounts.md` describes numbered directories, the three values, inheritance up the project chain, the `auto` pick, the fixed-account wait and the limit rule, and mentions neither weights nor pins.
- Review: D12: the glossary carries D12's `account` line, and the README's board fields name `account`.
- Review: D2: `pattern/PATTERN-config-layers.md`'s per-task section describes the project chain and drops "No board field carries a per-task beam setting".

## PATTERN changes

- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, both run by `hubreconcile`; a per-task setting is read only by `dobbyengine`'s one lookup up the board's project chain.

## Notes for the plan writer

- `hubgeom.BeamModes` already renders the root's and each beam's values with `LookupWithSource`; D11's column can extend it.
- The dobby tick already holds the board's entries; D2's chain builder can take them instead of reading `board.json` again.
- D9's run wait sits at both sites in `internal/shuttleengine/accountrelaunch.go` that take a false switch:
  `switchAccountAtLimit`, which hands it to `retryAPIError`, and `switchAtLoadLimit`, which leaves it to the load hold.
