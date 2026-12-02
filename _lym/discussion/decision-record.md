## Goal

beam.task_account sets the tasks' account apart from the orch's, and the board shows the account a running task uses

Takes: account-letters' letter values, resolution and row pick record
Delivers: D11 whole: beam.task_account in the per-task keys and the beam template, set only in the prime's or a beam's beam.yaml, refused on a plain project's entry; dobbyengine's one lookup gives a task its pinned row, else its entry's account, else the nearest place's task_account, else its account, and an orch its own account; the board's Settings table shows task_account and its place. It also builds D9's pin clauses and D13's task-worktree clause: the row's pin marker, written only by lym claude account set <letter> in a task worktree and cleared by set auto; a row without it is read only for display. PATTERN-config-layers' per-task section lists task_account. D14 whole: the README's account column, board.html, which gains the column, and lym board list --text show the resolved setting and, for a task with a row on the rendering machine, the latest session's letter, such as auto → B
Exports: the lookup's task account and orch account, which account-orch writes through and account-pick-admission resolves

## Scope

The part changes these packages:

- internal/dobbyengine (about 220 changed lines)
- internal/hubgeom (about 80 changed lines)
- internal/boardengine (about 300 changed lines)
- internal/boardcli (about 180 changed lines)
- internal/shuttleengine/claudeengine (about 150 changed lines)
- internal/claudecli (about 60 changed lines)
- internal/battencli (about 40 changed lines)
- pattern/PATTERN-config-layers.md (about 30 changed lines)

## Decisions

### D11 — beam.task_account sets the tasks' account apart from the orch's

**Decision:** beam.task_account joins the per-task beam settings, set only in the prime's or a beam's beam.yaml, and PATTERN-config-layers' per-task section lists it beside beam.account.
A task's account is its worktree row when the row carries the pin marker (D9), else its entry's `account` field, else, nearest place first up the chain `hubgeom` builds, that place's task_account, else its account.
A beam's or the prime's own orch account is its own account, else the nearest place above's account; task_account never reaches an orch.
A plain project's `account` field keeps meaning the account of the tasks under it, and a project takes no task_account.
The lookup stays `dobbyengine`'s one lookup, and the board's Settings table shows task_account and the place that set it beside account.

**Rationale:** The operator wants a project or beam to put itself and all its tasks on one account with one setting, and also to put its orch on one account without forcing its tasks'.

### D14 — The board shows the account a running task uses

**Decision:** The README's account column, `board.html` and `lym board list --text` show a task's resolved setting, and for a task with a row on the rendering machine the account its latest session took, such as `auto → B`.
A task with no row on the rendering machine shows its resolved setting alone, and a task set to a letter shows the letter.
`board.html` gains the account column the README carries.

**Rationale:** The operator decided on 2026-12-01 that the account a run uses is always shown; with a pick per session the latest session's account is the one the cell can name.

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
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - live-board-page-entry-account (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- tier0: the lookup gives a task under a beam setting task_account that value, a task under a place setting only account that account, a pin-marked row over both, a beam's orch its own account ignoring task_account, and refuses task_account on a plain project's entry (D11).
- Review: `pattern/PATTERN-config-layers.md`'s per-task section lists beam.task_account and describes D11's two settings and D1's letters (D1, D11).
- tier0: the board's account cell renders `auto → B` for a task whose row picked B, the setting alone for a task with no row, and `board.html` renders the column (D14).

## PATTERN changes

- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, both run by `hubreconcile`; a per-task setting is read only by `dobbyengine`'s one lookup up the board's project chain.
