## Goal

hubreconcile's walk renames default and account numbers to letters in beam.yaml and board entries

Takes: account-letters' legacy reading and letter list
Delivers: D1's walk steps: the value-rename step renames default and a number 1 to 26 in each walked worktree's beam.yaml and in every board entry holding an account value, run_settings or not, committed with the step's run_settings rename; a number above 26 is left as it is; on a hub that sets claude.account_letters, the hub-wide step first adds every letter the renames will write and the list lacks, and a rename whose letter the committed list lacks waits for a later walk; no machine file is touched
Exports: nothing new

## Scope

The part changes these packages:

- internal/hubreconcile (about 350 changed lines)
- internal/dobbyengine (about 150 changed lines)
- internal/boardengine (about 120 changed lines)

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

## Acceptance criteria

- tier1: `hubreconcile`'s walk renames `default` and a number to their letters in a worktree's beam.yaml and an entry's `account` field, an entry holding only an `account` field included;
  on a hub that sets the list, it adds a missing letter in a commit that lands before a worktree's beam.yaml rename to that letter, and holds that rename on a walk whose hub-wide step is skipped;
  and it leaves the machine file untouched (D1).
