## Goal

A hub names Claude accounts by letter, each machine maps a letter to a number, and every launch runs on a registered numbered account

Takes: account-registry's registry methods and login verbs
Delivers: D3 whole: claude.account_letters, refused in the worktree layer, claude.account_numbers as a Machine key, the positional default, the hub's letters while no list is set, the refusal of an unlisted letter and of a list write that drops a letter a board entry or beam.yaml names, the launch refusal naming register, login and the map key, and the glossary's account line. D4's letter form: login and run take a letter, and the chooser shows the letters this hub maps to each number. D1's steps but the walk: beam.account and an entry's account field take auto or a letter in every validator (beamsetting, dobbyengine, boardengine, boardcli, claudeengine), the template default becomes auto, every launch, an engine told no worktree included, runs on a registered number with its directory exported, a launch with no logged-in account is refused, and default, a legacy number 1 to 26 and a number above 26 read as D1 states. The worktree row's pick record holds the letter and number it took
Exports: the capability's letter resolution: a setting value to its letter and number, the hub's letters, and the row's pick record {letter, number}, which account-task-account renders on the board and account-pick-admission writes per launch

## Scope

The part changes these packages:

- internal/shuttleengine/claudeengine (about 600 changed lines)
- internal/beamsetting (about 40 changed lines)
- internal/dobbyengine (about 80 changed lines)
- internal/boardengine (about 80 changed lines)
- internal/boardcli (about 120 changed lines)
- internal/battencli (about 60 changed lines)
- internal/claudecli (about 80 changed lines)
- internal/shuttleengine (about 50 changed lines)
- internal/heddleengine (about 2 changed lines)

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - list-write-refusal-untested-past-comparison (class design, severity MEDIUM, open in rounds 1)
  - worktree-empty-letter-list-slips-refusal (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- tier0: account resolution never yields `default`; an engine told no worktree resolves `auto` over the registry; a launch with no logged-in registered account is refused naming the register and login verbs; `default` reads as `auto` and `2` as `B` while the hub's list holds only `A`; `27` is refused naming the letter list; on a hub that sets the list, a letter written as a letter that the list lacks is refused;
  with no list set and numbers 1 and 2 registered, `auto` takes its candidates from `A` and `B`;
  setting a list that lacks a letter a board entry's `account` field names is refused, naming the entry (D1, D3).
- tier0: the letter map resolves a mapped letter, a positional letter and two letters on one number, and refuses a launch on a letter mapped to an unregistered number naming the way forward (D3).
- Review: `internal/heddleengine/glossary.md`'s **account** line reads as D3 gives it (D3).
