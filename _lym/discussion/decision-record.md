## Goal

Claude account usage moves machine-wide, and every launch's status line records its account, kind, model and launch in a session ledger and sample log

Takes: account-registry's machine-wide directory and operator launch, and the machine's hub record in internal/hubregistry
Delivers: D6 whole: each account's usage record in the machine-wide store, written by the status line and the usage-limit switch with today's merge rule and lock; the once-only take of the newest per-hub reading; a block read as the latest of the machine store's and every hub's per-hub block. PATTERN-lym-files names machine-wide state under the user state dir. D7 whole: lym claude statusline <account> --kind --model --launch [--activity] on every launch lym builds, the operator launch included, with refreshInterval at the sample spacing; activity from the stamp or the transcripts; the ledger entry and the sample appended on a change or after a minute; 24-hour pruning; the named constants
Exports: the machine-wide usage record, the ledger entry {launch, account, hub, kind, model, last activity} and the sample {time, windows, active launches' kind and model} under the ledger's lock, which account-forecast reads

## Scope

The part changes these packages:

- internal/shuttleengine/claudeengine (about 1050 changed lines)
- internal/lymdirs (about 20 changed lines)
- internal/shuttleengine (about 250 changed lines)
- internal/claudecli (about 80 changed lines)
- PATTERN.md (about 2 changed lines)
- pattern/PATTERN-lym-files.md (about 20 changed lines)

## Decisions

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
  - minimum-active-time-constant-missing (class scope, severity MEDIUM, open in rounds 1)
  - open-creel-status-line-assertion-loosened (class design, severity MEDIUM, open in rounds 1)
  - status-line-kind-is-role-not-row-name (class design, severity BLOCKING, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- tier0: two hubs' status line calls for one account merge into the one machine-wide record; a block recorded by the usage-limit switch in one hub keeps the pick in another off that account; a block still ahead in any hub's per-hub record reads as a block;
  the first read of an account with no machine-store reading takes the newest per-hub reading across every hub the hub record names (D6).
- Review: `pattern/PATTERN-lym-files.md` describes machine-wide state under the per-user state directory (D2, D6).
- tier0: a status line call with kind, model and launch stamps the ledger and appends a sample only on a change or after the spacing; a call without `--launch` merges the reading and appends no sample;
  a call from outside any hub merges into the machine-wide store and stamps its launch with no hub;
  a launch whose activity stamp, or for a launch with no stamp whose subagent transcript, was written within the active span counts as active;
  a `default` call records nothing and succeeds; samples and entries past their age are pruned (D7).

## PATTERN changes

- `PATTERN-lym-files` — changes: Placing a file, temp dir, lock or link: tracked under `_lym`, never-tracked under `.lym` as a cache a fresh machine rebuilds or starts without, machine-wide state under the user state dir; named only by `lymdirs`; temp under `lymtemp`, lock paths via `lock`, links via `fslink`.
