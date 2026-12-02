# Claude accounts: lettered hub accounts over numbered machine accounts, forecast pacing, orch and task accounts inherited, shown on the board

## Goal

Every session lym starts runs on a numbered Claude account of the machine, never on the default `~/.claude` login.
A hub and its board name accounts by letter, the same on every machine, and each machine maps each letter to one of its account numbers.
An account's registration, usage and running sessions are facts of the machine, shared by every hub on it.
`auto` spreads sessions over the accounts and paces new runs from measured use, so a five-hour window nears its target as it resets instead of hitting its limit early.
A beam or the prime sets its orch's account apart from its tasks' account, both inherited, and an orch always runs on the account lym resolves.
The board, the overview, `lym beam status` and `lym claude account show` show the account each running task uses and each account's quota use.

## Scope

In: every point of the seven bundled notes of project `claude-accounts`, and the migration of today's values: `default`, account numbers in settings and entries, and claude.registered_accounts.

Out:

- Checking that a letter is the same login on every machine, such as by `organizationUuid`; the note `account-number-same-login` keeps that idea.
- Any change to a running session's account other than a relaunch: a forecast never stops or moves a running session.
- Accounts of an engine other than Claude; an engine without the account capability is never paced.

## Decisions

### D1 — Every launch runs on a numbered account; the setting takes `auto` or a letter

**Decision:** beam.account and a board entry's `account` field take `auto` or a hub letter, and the template default of beam.account becomes `auto`.
Every validator of the value takes these forms.
Every launch, an engine told no worktree included, runs on a registered numbered account; an engine told no worktree resolves `auto` over every registered number.
The launch exports the account's directory, keeping today's unset for a directory that resolves to `~/.claude`, which D2 refuses to register:
Claude Code reads `~/.claude` when the variable is unset and moves `.claude.json` when it is set to that directory,
as recorded in `internal/shuttleengine/claudeengine/accountenv.go` on `accountEnv.unset`.
With no registered account holding a login, a launch is refused, naming `lym claude account register` and `lym claude login` as the way forward.
A value written by an older build still loads: `default` reads as `auto`,
and a number `n` from 1 to 26 reads as the `n`-th letter, 1 as `A`, which counts as listed (D3) even while the hub's list lacks it.
Once read as a letter, a legacy number resolves through the machine's map as any letter does (D3),
so a map that sends that letter to another number moves the value to that number.
A legacy number above 26 has no letter: wherever a setting or entry names it, it is refused, naming the hub's letter list and the command that sets a letter,
and the walk leaves it as it is.
`hubreconcile`'s walk renames such a value on every walk, with no marker, through the value-rename step PATTERN-config-layers names, which this change extends:
in each walked worktree's beam.yaml, as the step does today, and in each board entry's `account` field, committed with the step's `run_settings` rename.
The extended step visits every board entry that holds an `account` value, with or without `run_settings`,
since `boardengine.RewriteRunSettings` passes over an entry whose `run_settings` is empty.
When the hub sets claude.account_letters, every letter the walk's renames will write that the list lacks is added to it and committed in the walk's hub-wide step,
before any entry's `account` field or worktree's beam.yaml is renamed;
a rename whose letter the committed list still lacks, as when the hub-wide step is skipped, waits for a later walk, and the legacy value keeps loading as read above.
`~/.claude` stays the shared directory the account directories link their settings, plugins and `CLAUDE.md` from.

**Rationale:** The operator decided lym keeps the default login out of its account handling, so only numbered accounts need logging in.
Reading the old values keeps a hub working across the version change, before and after the walk, and the walk makes the stored values say what they mean.

### D2 — The machine's accounts are a machine-wide registry with register and unregister verbs

**Decision:** The registered account numbers live in one machine-wide record under the per-user lym state directory,
in its own directory there, a sibling of the hubs directory, named by `internal/lymdirs`, and written under its lock through `internal/state`.
`lym claude account register <n>` adds `n` and its desktop launcher (D5).
When `~/.claude-account<n>` is absent it creates it and links `settings.json`, `plugins` and `CLAUDE.md` from `~/.claude` through `internal/fslink`,
each only when absent, never replacing an entry.
It refuses a number whose directory resolves to `~/.claude`.
`lym claude account unregister <n>` removes `n` and its launcher and leaves the directory and its login untouched.
A machine with no registry record seeds it once from the `~/.claude-account<n>` directories present, skipping a directory that resolves to `~/.claude`, as register refuses it;
a record holding no number is a present record and seeds nothing.
claude.registered_accounts, its per-window thresholds included, retires: it joins the retired account keys, which the machine layer still admits, reads as absent and warns of with the unset command.
The load-time migration of the older retired `accounts` list writes the machine-wide registry instead of claude.registered_accounts, and seeds no per-hub usage.
An account file row or a usage record that names `default` reads as no row or no record.

**Rationale:** An account is the machine's, not a hub's, so a per-hub machine layer cannot register it once for every hub; the hub registry is the precedent for machine-wide state.
This departs from the entry's Idea, which kept claude.registered_accounts under the letter map: that key is per hub, and the launchers and readings it would govern are per machine.
Seeding from the directories keeps every machine that already has account directories working without a step.

### D3 — A hub names accounts by letter; each machine maps each letter to a number

**Decision:** claude.account_letters, a list of single upper-case letters, sits in the hub's tracked default claude config and is unset by default;
a worktree layer that sets it is refused as the registered accounts are today.
While the hub sets no list, no letter is refused as unlisted, and the hub's letters (D9, D12) are every letter from `A` to `Z` whose number, through the map below, the machine registry (D2) holds;
once the hub sets the list, the rules below apply as written.
A write that sets the list is refused while the list lacks a letter that a board entry's `account` field or the prime's or a beam's beam.yaml names,
naming each such place, so the values the walk lettered stay listed.
claude.account_numbers, a Machine key in the hub's machine layer, maps a letter to an account number; two letters may map to one number.
A letter the map leaves out maps to its position in the alphabet, `A` to 1.
A letter written as a letter that the hub's list lacks is refused wherever a setting or entry names it, naming the list and the command that adds it.
A launch on a letter whose number the machine does not register, or whose directory holds no login, is refused, naming `lym claude account register` or `lym claude login` and the map key.
The glossary's **account** line becomes: one Claude login on a machine, its number `<n>`, the login in `~/.claude-account<n>`; a hub and its board name one by a letter that each machine maps to a number, or `auto`. Never: profile, plan.

**Rationale:** The board is shared by every machine of a hub while account numbers differ per machine, so the board can only name a machine-independent letter.
The positional default makes Neve's existing `1` and `2` into `A` and `B` with no machine file write, which no reconcile may make.
Leaving the list unset by default keeps a hub on `auto` spread over every registered account across the upgrade.

### D4 — `lym claude login` and `lym claude run` start Claude on one account in the operator's terminal

**Decision:** `lym claude login [<letter>|<n>]` starts Claude in the foreground of the operator's terminal with that account's CLAUDE_CONFIG_DIR exported, so the operator types `/login`; lym types nothing.
It skips the login check D3 applies to a launch, since a first login is its purpose.
`lym claude run [<letter>|<n>]` does the same for an operator's own session, keeping the login check and passing the words after `--` to `claude`.
A letter needs a hub and is resolved through D3; a number needs only the registry.
Given no account, either verb lists the registered accounts, each with its number, the letters this hub maps to it when run in a hub, and whether it holds a login, and reads the choice from the terminal;
on a standard input that is no terminal it refuses, naming the forms that pass an account.
The child is logged through `internal/logger` and waited on, as PATTERN-child-processes asks; it is the operator's own interactive session, never an agent lym drives, so it never takes a print flag and needs no reed pane.

**Rationale:** The operator asked for one simple login step per account about once a month, with no command line needed (D5).

### D5 — One desktop launcher per registered account

**Decision:** `internal/desktoplauncher` writes `lym-account-<n>` beside the hub launchers, in the same form per platform as `lym-hub-<shortname>`, opening a terminal that runs `lym claude login <n>`.
Registering an account adds its launcher and unregistering removes it.
`lym machine start` keeps the launchers equal to the registry: it adds a missing one and removes one whose number the registry lacks; its removal of gone hub launchers matches only hub launchers.
The launchers are machine-wide and never depend on which hubs the machine owns.

**Rationale:** The operator wants a login to need no command line, and an account is the machine's.

### D6 — Usage readings and limit blocks are machine-wide

**Decision:** Each account's usage record, its window readings and its usage-limit block, moves from the hub's `.lym` to the machine-wide store under the per-user lym state directory, named by `internal/lymdirs`.
Every writer, the status line's reading and the usage-limit switch's block alike, writes it, and every reader reads it, with today's merge rule and lock.
The first read of an account with no machine-store reading takes, once, the newest per-hub reading by its read time from every hub the machine's hub record names;
after that the per-hub window readings are left unread.
Until a per-hub record's block has passed, an account's block reads as the latest of the machine store's and the per-hub records of every such hub.

**Rationale:** The operator decided an account's usage is a fact of the machine; the scribe hub picked a nearly spent account because it had no readings of its own.
Taking the per-hub readings once keeps every account read across the upgrade, and reading every hub's per-hub block keeps an account blocked at the upgrade from being picked again.

### D7 — The status line records which kind of session is burning each account

**Decision:** Every launch lym builds sets its session's status line to `lym claude statusline <account> --kind <kind> --model <model> --launch <id>`,
where `<account>` is the account number, `kind` is the row name for a run's producer, perch or fixer, `orch` for an orch, `operator` for D4's sessions, and the role name otherwise,
`model` is the model key the launch resolved, and `id` is the launch's own id.
Every launch sets the status line's `refreshInterval` to the sample spacing,
and a launch whose hooks touch an activity stamp also passes `--activity <path>`, that stamp's path.
Claude Code runs the status line at a session's start or resume, on each new assistant message, when `/compact` finishes, on a permission or vim mode change,
on each `refreshInterval` tick, and when a window in its last payload reaches its reset, debounced at 300 ms.
Its documentation says these event-driven triggers can go quiet while the main session waits on background subagents;
the part of the page read states nothing of a long foreground tool call
(code.claude.com/docs/en/statusline, read 2026-12-02 with Claude Code 2.1.334 installed).
A session can therefore burn quota through its forks while its status line runs only on the timer,
so a launch counts its activity from a signal its forks also move:
the activity stamp, which every tool call, a fork's included, and every compaction touch,
or, for a launch with no stamp, such as an orch or D4's sessions, the newest write time of the session's transcript and its subagents' transcripts,
found from the payload's `transcript_path`.
Each status line call merges the reading (D6), stamps the launch's entry in the machine-wide session ledger with its account, hub, kind, model and last activity,
and appends a sample to the account's sample log: the time, each window's used percentage and reset, and the kind and model of each launch active at that time.
A launch's last activity is its activity stamp's time when it passes one, and its transcripts' newest write time otherwise.
A launch whose last activity lies within the active span, 10 minutes, counts as active.
A sample is appended only when a window's reading changed or a minute has passed since the last one; samples and ledger entries older than 24 hours are pruned on write.
A call without `--launch`, from a session launched before the change, merges the reading and appends no sample;
a call naming `default` records nothing and prints the bar's line without an error.
A call from a session outside any hub, such as a D4 login started from D5's launcher, merges the reading into the machine-wide store and stamps its launch with no hub.
The span, the sample spacing, the pruning age and D8's minimum active time are named constants in `claudeengine`.
The design reads only the `rate_limits` field of Claude Code's status line payload, which lym reads today, and its `transcript_path`;
the kind, model and launch ride on lym's own command line.

**Rationale:** The forecast needs use rates per kind of session and the sessions running at the time, and the status line is the one reading lym already takes per session.

### D8 — The forecast: measured rates per kind and model, burn over a five-hour horizon

**Decision:** From two consecutive samples of one account in one window period that both hold an active launch (D7),
the rise in used percentage is shared equally among the launches active at the later sample.
A key's rate for a window is its summed share of the rise over the rate span divided by the summed active time of its launches in that span, in points an hour per launch,
and never less than one point divided by that active time, so a span in which the percentage did not tick bounds the rate rather than zeroing it.
Keys run first by kind and model, then by kind, then for the whole account;
the first key whose launches' active time within the rate span reaches the minimum active time, 15 minutes, gives the rate, and a launch none of whose keys reaches it has no rate.
An account's burn in a window is the sum of the rates of its active launches and of its open reservations (D10); one with no rate adds nothing.
A window's forecast is its used percentage plus the burn times its horizon: the hours to its reset, capped at five hours.
A window whose reset has passed counts as fresh: 0% used, its whole length left.
A window an account with readings never reported is one its plan lacks and never binds.
An account admits one more session of a kind and model when, in every window with a reading, the forecast with that session's rate added stays at or under the target;
this check always applies.
An account none of whose keys reaches the minimum active time also admits only while its active launches and open reservations number fewer than 2, a named constant.
claude.pacing.enabled (default true), claude.pacing.target (default 85, percent) and claude.pacing.rate_span (default 1h) are Machine keys in the hub's machine layer;
a rate_span over D7's pruning age is refused at config load, naming the key and the limit.
Each hub's admissions and picks apply its own values, and with pacing off every account admits and D9 orders by room alone.

**Rationale:** The operator asked for each five-hour window to reach about 80–90% at its reset, estimated from real data, treating every account alike so one mechanism serves a Max and a Team account; the entry asks for pacing's switch and rate span as keys.
The five-hour horizon lets the seven-day window refuse only a burn that would pass the target within the next five hours, so the week is spent rather than hoarded, while D9 orders it.

### D9 — `auto` is picked per fresh session

**Decision:** Every fresh launch of an `auto` worktree picks anew; the candidates are the hub's letters, while the hub sets no list every letter whose number the registry holds (D3), one per distinct number, or every registered number for an engine told no worktree, whose account holds a login and is not blocked by a usage limit.
The order is: first the accounts that admit the session (D8), the one whose seven_day window resets first, an account with no seven_day reading after every one with one,
a tie to the most five_hour room under the target, a tie again to the first letter;
with none admitting, the account with the most room under the target in its tightest window, since a forecast never stops a run.
A run's first launch takes the account its dobby reservation names (D10) while the reservation is open and the account is still a candidate, and picks afresh otherwise.
A resume stays on the account its run directory records, and the transcript lookup and a resume's transcript copy read that record, not the row; a fork shares its parent's session.
A resume of a run whose directory records `default`, or a number the registry no longer holds, such as a task run started before the upgrade,
relaunches with a resume on a freshly resolved account, carrying the transcript as D12 does for the orch.
A resume moves only there, in the usage-limit relaunch and in the orch relaunches of D12 and D13.
The usage-limit relaunch decides `auto` from the resolved setting, not from the row:
under `auto` it takes this pick with the blocked account excluded, after recording the block (D6); under a letter, or with no other candidate, it waits for the reset as today.
A worktree's row gains a pin marker, which only `lym claude account set <letter>` run in a task worktree writes, and `lym claude account set auto` there clears;
a row carrying it is a pin that wins over the chain lookup (D11), and a cleared row returns the task to the chain.
A launch and the usage-limit relaunch write only the row's pick record, the letter and number latest taken, for display.
A row without the marker, every row an older build wrote included, is no pin and is read only for display.
A worktree's creation checks that its setting resolves, refusing early, and picks nothing.
The pick by expiring quota and the threshold check are removed.

**Rationale:** The operator wants a run's next session to leave an account over its pace before the limit hits, and weekly quota left at its reset is lost, so the week that resets first is spent first within the five-hour pacing.

### D10 — Dobby starts a run only while an account can carry it

**Decision:** Before dobby starts a task's run, it asks the engine's account capability to admit and reserve one session of the run's first row on the task's resolved account:
under `auto`, the account D9's order takes among the admitting ones; under a letter, that account.
A refusal leaves the task waiting for its next pass, and `lym batten overview` names it as waiting for account room, with the account and its forecast.
The admission reads the ledger, the samples and the reservations, decides, and writes the reservation in one hold of the session ledger's lock,
so two hubs' dobbies on one machine see each other's.
The reservation records its own id, its account, and the kind and model of the run's first row, by which D8 rates it.
Its id reaches the run's first launch, which takes it as its `--launch` id (D7), so that launch's first status line call finds and removes the reservation.
That launch renews the reservation when it starts and takes the reserved account while the reservation is open (D9).
A reservation lapses 10 minutes after it was written or last renewed;
Claude Code runs the status line once at a session's start (D7), so a started launch removes its reservation well within the lapse.
An engine without the account capability is always admitted.
Runs in flight go on, and only a usage limit, never a forecast, stops a session.
Bound: pacing holds only dobby's run starts.
A hand `lym batten run` pass, an operator's own session (D4) and a running run's later sessions are not held, and count in a forecast only once active; the hub's run caps still apply on top and stay the way to hold starts by hand.
Reservations do not cross machines: an account shared by two machines is paced only through each machine's own readings.

**Rationale:** The board entry asks that only new starts wait; a run that stops halfway on a spent window costs more than one that never started.
Gating at the dobby, not at a session launch, keeps a running run's rows from stalling on a forecast.

### D11 — beam.task_account sets the tasks' account apart from the orch's

**Decision:** beam.task_account joins the per-task beam settings, set only in the prime's or a beam's beam.yaml, and PATTERN-config-layers' per-task section lists it beside beam.account.
A task's account is its worktree row when the row carries the pin marker (D9), else its entry's `account` field, else, nearest place first up the chain `hubgeom` builds, that place's task_account, else its account.
A beam's or the prime's own orch account is its own account, else the nearest place above's account; task_account never reaches an orch.
A plain project's `account` field keeps meaning the account of the tasks under it, and a project takes no task_account.
The lookup stays `dobbyengine`'s one lookup, and the board's Settings table shows task_account and the place that set it beside account.

**Rationale:** The operator wants a project or beam to put itself and all its tasks on one account with one setting, and also to put its orch on one account without forcing its tasks'.

### D12 — An orch found alive runs on a usable account of its setting

**Decision:** When `orchcli`'s beam-up finds the orch strand alive, such as after reed rebuilt it from its stored launch line, it checks the account the strand launched under against the orch's setting:
under a letter, the launched number must be the letter's number; under `auto`, the launched account must be a registered, logged-in, unblocked account of one of the hub's letters,
while the hub sets no list every letter whose number the registry holds (D3).
On a failed check it relaunches the orch with a resume on a freshly resolved account, carrying the transcript as the usage-limit relaunch does; a passing orch is left alone.
An orch whose launch recorded no account, or `default`, fails the check.
A refresh or distill is a clear cycle that keeps its session process, so it builds no launch line; the account reaches the orch at its next launch, beam-up or D13's move.
`lym beam create` resolves the new beam's account before its first orch launch.

**Rationale:** The prime's orch ran on `~/.claude` because a stored launch line replayed the account it first launched under, so the row's pick never reached the session.
Checking usability rather than equality keeps an `auto` orch from relaunching each time the forecast order shifts.

### D13 — `lym claude account set` moves a running orch

**Decision:** Run in the prime's or a beam's worktree, `lym claude account set <letter|auto>` writes beam.account in that worktree's beam.yaml through the config verb's own write and commit.
When that place sets no task_account, it first writes the tasks' account as the lookup resolved it before the change into task_account, so the tasks keep their account.
It then hands the orch's relaunch, the resume relaunch D12 uses on the newly resolved account, to a detached child started as `orchcli` starts its detached watcher,
so the relaunch outlives the calling session, which is the orch itself when the orch runs the verb through its own shell;
the verb returns once the child has started, and the conversation goes on in the relaunched orch.
Run in a task worktree it pins the row to a letter, or with `auto` clears the pin (D9).
Bound: it changes the place's own orch account and that of each beam below that sets no account;
D12 relaunches such a beam's orch at its next beam-up when its launched account fails D12's check under the new setting:
under a letter, an orch on any other number; under `auto`, only an orch on an unusable account.
the task_account it writes no longer follows a later change of the account at a place above.
The tasks' accounts stay as they are, and a running task session keeps its account.

**Rationale:** The operator could move the orch only by `/login` inside the session, outside every lym mechanism, and an orch left on a spent account stops following up its runs.

### D14 — The board shows the account a running task uses

**Decision:** The README's account column, `board.html` and `lym board list --text` show a task's resolved setting, and for a task with a row on the rendering machine the account its latest session took, such as `auto → B`.
A task with no row on the rendering machine shows its resolved setting alone, and a task set to a letter shows the letter.
`board.html` gains the account column the README carries.

**Rationale:** The operator decided on 2026-12-01 that the account a run uses is always shown; with a pick per session the latest session's account is the one the cell can name.

### D15 — The overview, `lym beam status` and `lym claude account show` show each account's quota

**Decision:** `lym batten overview` and `lym beam status` show every registered account of the machine: its number and the letters this hub maps to it,
each window its plan has with the used percentage, the reset time, the reading's age and the forecast at the horizon;
a window the plan lacks named as absent, a reading older than its window marked stale, and an active usage-limit block named.
`lym claude account show` names each account by letter and number and adds the forecast and the active launches per kind.
The README's per-account Settings rows read the machine-wide store and name the account by letter and number.

**Rationale:** The operator looks at the overview and beam status, and a plan with no five-hour limit must read as such rather than be left out.

### Added after Discussion (parent, 2026-12-02): Lettered accounts wait for config-version-skew

Decision: This motif is not ordered after config-version-skew, since it lands no code. When raddle splits the Sketch, every part that writes a letter to a board entry or beam.yaml depends on config-version-skew while that task is not landed, so no older build on another machine meets a lettered account it refuses. The Open risks line on it goes.

Rationale: config-version-skew is a draft task the operator has not released; ordering a design-only run after it would stall the design, while ordering the code parts after it closes the gap where it arises.

### Added after Discussion (arbiter, 2026-12-02): F15: the config-version-skew gap is closed by ordering the code parts, and its Open risks line goes

Decision: This design run is not ordered after config-version-skew (T7). When the Sketch is split into code parts, every part that writes a letter to a board entry's account field or to a beam.yaml (D1's walk and value rename) depends on config-version-skew while that task has not landed, so no older build on another machine meets a lettered account it refuses. As the entry 'Lettered accounts wait for config-version-skew' already states, delete the Open risks bullet that begins 'D1's walk writes letters that an older build on another machine refuses until it updates' in full, with no replacement line.

Rationale: config-version-skew is a draft task the operator has not released, and this run lands no code, so ordering the design after it would stall the design; ordering the code parts that write letters after it closes the gap where it arises. Recording the deletion as a named edit lets the next round's fixer remove the stale bullet without asking again.

## Constraints

- PATTERN-config-layers: every new key goes through `configengine` and is classified in its module's `ConfigSpec`; claude.account_numbers and the pacing keys are Machine keys, and claude.account_letters is refused in the worktree layer.
  The value rename of D1 runs in `hubreconcile`'s walk on every walk, its value-rename step extended to each board entry's `account` field,
  never in a machine file, which no reconcile touches.
- PATTERN-config-layers: beam.task_account is read only through `dobbyengine`'s one lookup, and the hub's default beam.yaml takes it no more than it takes account.
- PATTERN-lym-files: the machine-wide registry, usage store, session ledger and sample log are named only by `internal/lymdirs` under the per-user lym state directory; their locks come from `internal/lock`.
- PATTERN-tolerant-records: the registry, ledger, sample log and usage records are Go-written JSON read through `internal/state`, never refusing an unknown key.
- PATTERN-shuttle-provider-seam: the forecast, pick, ledger and admission live in `internal/shuttleengine/claudeengine`; dobby, batten and board reach them only through `shuttleengine`'s account capability.
  The registry, the launched-account record and the usage store reach `lym machine start`, `orchcli` and the overview only through that capability.
- PATTERN-child-processes: D4's `claude` child is logged and waited on.
- PATTERN-daemon-wakeups: a task waiting for account room is re-checked on dobby's own pass and adds no wait loop.
- PATTERN-refusal-way-forward: every new refusal names its way forward.

## Auto-mode assumptions

- The pacing target's default, 85% (D8), is the middle of the operator's 80–90%.
- A letter absent from the machine's map maps to its position (D3).
- The minimum active time's default, 15 minutes (D8), is a quarter of the rate span's default.
- Register creates a missing account directory and its links (D2).

## Open risks

- The equal share among active launches spreads a heavy row's burn over a light one in the same sample; the per-kind means separate them only as samples accumulate.
- A session launched before the change runs a status line without `--launch` for its whole life, since a resume line is never rebuilt:
  it counts as burning nothing until it ends or relaunches, its burn is charged to the launches active beside it, overstating their keys' rates over the rate span,
  and a task run's next fresh launch, or an orch's D12 or D13 relaunch, rebuilds the line.

## Acceptance criteria

- tier0: account resolution never yields `default`; an engine told no worktree resolves `auto` over the registry; a launch with no logged-in registered account is refused naming the register and login verbs; `default` reads as `auto` and `2` as `B` while the hub's list holds only `A`; `27` is refused naming the letter list; on a hub that sets the list, a letter written as a letter that the list lacks is refused;
  with no list set and numbers 1 and 2 registered, `auto` takes its candidates from `A` and `B`;
  setting a list that lacks a letter a board entry's `account` field names is refused, naming the entry (D1, D3).
- tier1: `hubreconcile`'s walk renames `default` and a number to their letters in a worktree's beam.yaml and an entry's `account` field, an entry holding only an `account` field included;
  on a hub that sets the list, it adds a missing letter in a commit that lands before a worktree's beam.yaml rename to that letter, and holds that rename on a walk whose hub-wide step is skipped;
  and it leaves the machine file untouched (D1).
- tier0: the registry seeds from the `~/.claude-account<n>` directories present when absent, skipping one that resolves to `~/.claude`, and not when present and empty; register adds a number, creates a missing directory, links only the absent shared entries and refuses a directory resolving to `~/.claude`; unregister removes the number and leaves the directory; a machine file holding claude.registered_accounts loads it as absent with the retired-key warning (D2).
- tier0: the letter map resolves a mapped letter, a positional letter and two letters on one number, and refuses a launch on a letter mapped to an unregistered number naming the way forward (D3).
- tier1: `lym claude login` exports the account's directory for the child on an account with no login, `lym claude run` refuses one, and with no account given on a non-terminal standard input both refuse naming the forms that pass one (D4).
- tier0: register writes `lym-account-<n>` in each platform's form running `lym claude login <n>`, unregister removes it, and the machine-start reconcile adds a missing one, removes an unregistered one and leaves hub launchers alone (D5).
- tier0: two hubs' status line calls for one account merge into the one machine-wide record; a block recorded by the usage-limit switch in one hub keeps the pick in another off that account; a block still ahead in any hub's per-hub record reads as a block;
the first read of an account with no machine-store reading takes the newest per-hub reading across every hub the hub record names (D6).
- tier0: a status line call with kind, model and launch stamps the ledger and appends a sample only on a change or after the spacing; a call without `--launch` merges the reading and appends no sample;
  a call from outside any hub merges into the machine-wide store and stamps its launch with no hub;
  a launch whose activity stamp, or for a launch with no stamp whose subagent transcript, was written within the active span counts as active;
  a `default` call records nothing and succeeds; samples and entries past their age are pruned (D7).
- tier0: an account at 50% with 4 hours to its five_hour reset and 8 points an hour per run admits a first run, forecast 82%, and refuses a second, forecast 114%; an open reservation counts in the burn;
  a seven_day window at 50% resetting in 120 hours with 2 points an hour per run admits a first run (forecast 60%) and a second (70%), where projecting to its reset would forecast 290% and refuse;
  a rise between samples of which one holds no active launch is attributed to no key; a passed reset reads fresh, an unreported window never binds;
  an account whose samples show a rise of 0 over less than the minimum active time admits two sessions and refuses a third; an account at 95% with no rate refuses;
  two launches of one key active together for an hour over a 16-point rise rate the key at 8 points an hour;
  a key with 20 minutes' active time and no rise rates a session at 3 points an hour, not 0;
  a rate_span over the pruning age is refused at load; and pacing off admits all (D8).
- tier0: the pick takes, among admitting accounts, the one whose seven_day resets first, an account with no seven_day reading after those with one, with none admitting the most room;
  it skips a blocked account, takes a reservation's account for a run's first launch only while the reservation is open, keeps a resume on its recorded account,
  relaunches a run recorded on `default` or on a number the registry lacks with a resume on a freshly resolved account, moves a usage-limited `auto` resume to another account,
  and keeps a pin-marked row over the chain until `set auto` clears it; a row an older build wrote with a number value does not override a changed entry `account` or a beam's task_account (D9).
- tier1: dobby leaves a task unstarted while no account admits it and starts it once a reading frees room, the overview names it as waiting for account room, a reservation written by one hub's admission is counted by another's,
  two admissions on one account that interleave admit no more than the forecast allows, and the run's first status line call removes the reservation (D10).
- tier0: the lookup gives a task under a beam setting task_account that value, a task under a place setting only account that account, a pin-marked row over both, a beam's orch its own account ignoring task_account, and refuses task_account on a plain project's entry (D11).
- tier1: beam-up relaunches an alive orch launched on `default` or on a number its letter no longer maps to, with a resume, and leaves an `auto` orch on a usable account alone (D12).
- tier1: `lym claude account set B` in the prime writes beam.account, writes the tasks' previous account into an unset task_account,
  and its detached child completes the orch's relaunch on B after the calling process exits;
  a beam below that sets no account has its orch relaunched on B at its next beam-up, and after `set auto` an inheriting orch on a usable account is left alone (D13).
- tier0: the board's account cell renders `auto → B` for a task whose row picked B, the setting alone for a task with no row, and `board.html` renders the column (D14).
- tier0: the overview's account block names an absent window as absent, marks a reading older than its window stale, and shows letter and number (D15).
- Review: `lym claude account show`, the overview and `lym beam status` name each account by letter and number and show the forecast (D15).
- Review: the beam template's account comment, the claude template's key comments and `docs/overview.md`'s account passage describe letters, `auto`, task_account, the forecast and the pacing keys, and no longer name `default` or the thresholds (D1, D3, D8, D11).
- Review: `internal/heddleengine/glossary.md`'s **account** line reads as D3 gives it (D3).
- Review: `pattern/PATTERN-config-layers.md`'s per-task section lists beam.task_account and describes D11's two settings and D1's letters (D1, D11).
- Review: `pattern/PATTERN-lym-files.md` describes machine-wide state under the per-user state directory (D2, D6).
- Review: `internal/shuttleengine/claudeengine/doc.go`'s account passage describes letters, the registry, the forecast pick and the status line's flags,
  and no longer names `default` or the thresholds (D1, D7, D9).

## PATTERN changes

- `PATTERN-lym-files` — changes: Placing a file, temp dir, lock or link: tracked under `_lym`, never-tracked under `.lym` as a cache a fresh machine rebuilds or starts without, machine-wide state under the user state dir; named only by `lymdirs`; temp under `lymtemp`, lock paths via `lock`, links via `fslink`.
- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, both run by `hubreconcile`; a per-task setting is read only by `dobbyengine`'s one lookup up the board's project chain.

## Notes for the plan writer

- The PATTERN-config-layers change keeps its overview line; its background change is the one the Review criteria name.
- The hand-opened launch in `internal/shuttleengine/claudeengine/command.go` already resolves an account and writes a status line; D4's verbs may build on it.
