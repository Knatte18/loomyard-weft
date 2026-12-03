## Goal

An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch

Takes: account-pick-admission's relaunch on a freshly resolved account, account-task-account's lookup and task_account, and the launched-account record
Delivers: D12 whole: beam-up checks an alive orch's launched account against its setting and relaunches it with a resume when the check fails; lym beam create resolves the account before the first orch launch. D13's prime and beam steps: lym claude account set <letter|auto> in the prime or a beam writes beam.account through the config verb, first writing the tasks' resolved account into an unset task_account, and hands the orch's relaunch to a detached child started as orchcli starts its watcher
Exports: nothing new

## Scope

The part changes these packages:

- internal/orchcli (about 550 changed lines)
- internal/claudecli (about 200 changed lines)
- internal/shuttleengine/claudeengine (about 150 changed lines)
- internal/shuttleengine (about 50 changed lines)
- internal/beamcli (about 40 changed lines)

## Decisions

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

- A session launched before the change runs a status line without `--launch` for its whole life, since a resume line is never rebuilt:
  it counts as burning nothing until it ends or relaunches, its burn is charged to the launches active beside it, overstating their keys' rates over the rate span,
  and a task run's next fresh launch, or an orch's D12 or D13 relaunch, rebuilds the line.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - account-set-in-beam-untested (class design, severity MEDIUM, open in rounds 1)
  - dead-orch-resumes-on-unchecked-recorded-account (class design, severity MEDIUM, open in rounds 1)
  - detached-move-and-renew-wiring-untested (class design, severity MEDIUM, open in rounds 1)
  - local-layer-beam-account-wins-over-account-set (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-understates-door-and-radius (class consistency, severity MEDIUM, open in rounds 1)
  - move-relaunch-races-watcher-restart (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- tier1: beam-up relaunches an alive orch launched on `default` or on a number its letter no longer maps to, with a resume, and leaves an `auto` orch on a usable account alone (D12).
- tier1: `lym claude account set B` in the prime writes beam.account, writes the tasks' previous account into an unset task_account,
  and its detached child completes the orch's relaunch on B after the calling process exits;
  a beam below that sets no account has its orch relaunched on B at its next beam-up, and after `set auto` an inheriting orch on a usable account is left alone (D13).
