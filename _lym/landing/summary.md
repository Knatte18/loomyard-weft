# Two autonomy levels, a three-verdict table, and the carry-over from off

`beam.autonomy` takes `halts` or `full`, and `halts` is the default.
The level `off` is gone.
The settlement table drops the run-machinery and setting rows, gains the verdict `module`, and folds the note rows into one `note-to-task` row.
Hubs at `off` are carried to `halts` by a reconcile that mails the prime orch one notice.

## Why

Run machinery is core: the orch settles a run's stops at every level, so `off` and `halts` differed in three rows only.
Operators hardly ever ran at `off`, and the table's setting, `lym` and `none` verdicts described mechanisms that no longer vary by level.

## What changes

### Levels and verdicts

- `internal/stopclass` holds the levels `halts` and `full` and the verdicts `operator`, `orch` and `module`.
  A level that does not read, and a refused value, answer the `halts` cell; the separate unread verdicts go.
  An unread level reads no cell override.
- `stopclass.Settle` takes no level.
- `AllowedOverrides` allows `operator` and `orch` on an `operator` or `orch` cell, and `operator` on a `module` cell.
  It allows no `orch` on the `halts` cell of `note-to-task`, `release-draft`, `intake` or `tidy-remove-note`.
  `feature-note`, `profile-or-project`, `set-autonomy`, `end-review` and `vet-issue` stay closed to overrides.
- `lym beam autonomy`, `AUTONOMY.md`, the overview, the status bar toggle and the hub view render the new table and the two levels.
  `TestAutonomyLevels_ComparedOnlyInStopclass` drops `off` and keeps its other forms.

### Run machinery and settings at every level

These rows leave the table and their mechanisms run at every level:
`budget-accept`, `blocking-escalate`, `hard-cap-extend`, `arbiter-ruling`, `tackler-hand-back`, `landing-rerun`,
the stall chain, `knock-off`, the answering steps of `internal/autonomyengine` (`autonomy-route`, `answerer-start`, `held-round-hold`), `beam-drained`, `file-recurring` and `orch-wake`.

- `beam.orch_wake_batched`, `motif.discussion.interactive`, `loom.raddle.auto_approve` and `drift.judge_interactive` decide at every level.
- `drift.judge_ask_parent` decides at every level, and its default becomes `true`.
  An unanswered judge's ask halts the run with the rulings unstored, and the `internal/driftengine/template.yaml` comment now says so.
- The template comments in the beam, loom, motif and drift templates name no level condition for these keys.

### The table, rows that change

Before, the table had the columns `off`, `halts` and `full`, with the verdicts `operator`, `orch`, `lym`, `none` and `setting`.
Now it has `halts` and `full` with `operator`, `orch` and `module`:

| Row | Before (`off` / `halts` / `full`) | After (`halts` / `full`) |
| --- | --- | --- |
| `cancel` | operator / operator / orch, reports | operator / orch, reports |
| `note-to-task` (new) | replaces `task-from-note` (operator / operator / orch, reports), `darn-from-triage`, `darn-from-note` and `motif-from-note` (operator / operator / lym), and `triage-agent-start`, `triage-agent-darn` and `triage-agent-skip` (none / none / lym) | operator / module |
| `release-draft` | operator / operator / orch, reports | operator / orch, reports |
| `queue-move` | operator / orch, reports / orch, reports | orch, reports / orch, reports |
| `feature-note` | operator / operator / operator | operator / operator |
| `research-note`, `note-remove-merge` | operator / operator / orch, reports | operator / orch, reports |
| `tidy-remove-note` | operator / operator / lym | operator / module |
| `project-or-wide`, `profile-triage-keys`, `set-triage-keys`, `set-hub-wide-key`, `heddle-rule`, `adopt`, `other-hub`, `orch-choice` | operator / operator / orch, reports | operator / orch, reports |
| `profile-or-project`, `set-autonomy`, `end-review`, `vet-issue` | operator / operator / operator | operator / operator |
| `set-other-key` | operator / orch / orch | orch / orch |
| `set-capacity` | operator / orch, reports / orch, reports | orch, reports / orch, reports |
| `intake` | none / none / lym | operator / module |
| `intake-by-orch` | operator / operator / orch, reports | operator / orch, reports |
| `discussion`, `drift-judge` | setting / lym / lym | removed |
| `raddle-proposal` | setting / orch / orch | removed |
| `orch-wake` | orch / orch / setting | removed |

The rendered after table is in `docs/overview.md`, and `lym beam autonomy` prints it.

### `module` and `note-to-task`

At `full` the autonomy module takes the `module` rows.
For `note-to-task` it starts the triage agent over a triage line's notes.
The agent bundles them into darn or motif tasks and skips notes with a reason.
The module mails the orch what the agent hands on, and each such mail, and each mail of a failed triage step, carries the instruction that gives the orch that step.
The orch bundles, promotes or skips a note of this row only on such a mail.
The module promotes and releases no entry itself: the triage agent releases the tasks it makes where `release-draft` answers `orch`, and every other draft is offered to the orch.
Intake, the triage agent and the tidy removal in `internal/dobbyengine` act on `module` from now on.
`research-note` and `note-remove-merge` still give the orch those steps on its own.
The orch role files, the board-policy skill and the glossary name `note-to-task` where they named the note rows, and the glossary lines drop `off`.

### Operator-only steps

This change adds no hold or Slack-post logic.
A halt stamped `settle: operator`, such as one waiting on `lym tenter approve`, is held at every level with the step named and posted to Slack;
the change announces that to hubs in the reconcile notice and in `docs/overview.md`.

### Carry-over of hubs and records

`hubreconcile` runs the reinterpretations, registered in `internal/configreg`:

- `off` and `false` in `beam.autonomy` become `halts` in tracked worktree files and tasks' `run_settings`.
  The local-layer carry now runs on every walk with no marker, so a value an older binary writes later is caught too.
  The prime's local file is not rewritten; the notice names `lym config beam --layer local --set autonomy=halts` to run in the prime.
- `beam.autonomy_cells` entries fold: a cell on a row folded into `note-to-task` moves there at its level, the strictest verdict winning, `operator` over `orch` over `module`.
  A cell whose row, level or verdict no longer exists goes, such as `task-from-note@halts: orch`.
  Files that still hold such a cell are skipped and block no config write.
  The fold also runs on each walked worktree's tracked `beam.yaml`.
- An explicit `drift.judge_ask_parent: false` is dropped once, behind one marker per change, from the hub base file, the profile blocks and entries' `run_settings`, and once per machine from each worktree's local layer.
- The config check refuses a layer holding `off`, with the rename's way forward.
- `stopclass.ReadStampedLevel` reads a stored stamp of `off` or `false` as `halts`; the strip of a line's level stamp in `internal/autonomyengine` still takes `off`.
- The prime orch gets one reconcile notice naming each change made, each layer that sets `motif.discussion.interactive`, `loom.raddle.auto_approve` or `drift.judge_interactive` to `true`,
  the widening of `queue-move`, `set-other-key` and `set-capacity`, the changes a hub at `halts` gets with no key set,
  the arbiter's accept of a round whose open BLOCKING findings are all deferred, which a hub at `full` gets,
  each dropped `operator` or `held` cell of a run-stop row, and each dropped `orch` override on a `halts` cell that the new table closes.

## Design decisions

- The widening: `queue-move`, `set-other-key` and `set-capacity` move from the operator to the orch on a hub carried from `off`, on one whose `beam.yaml` sets no `beam.autonomy`, and on an unread level.
  The orch's role still enforces all three, and the orch still reports each queue move and capacity change in its pane.
- A hub at `halts` that sets none of the keys sees landings and settles go to the batched report, since `beam.orch_wake_batched` ships as `landing,lym-settle`.
  It also gets the answerer, the nudge, the piecer, the knock-off post, the landing re-run, the arbiter's rulings, the escalation of a round past its budget with an open BLOCKING finding, the hard cap's extra round, the tackler's hand-back and the hold on a `settle: operator` halt.
- Escalation to the arbiter is new at `halts`: `blocking-escalate` read `none` there, so a round past its budget with an open BLOCKING finding on a Bouncer row without `blocking_escalates` now escalates.
- The arbiter's accept of a round whose open BLOCKING findings are all deferred is new at `full`.
  A red-gate round whose open BLOCKING findings are all deferred still goes to the parent at once, by the arbiter's hand-on rule, while `RuleBudget` in `internal/arbiterstop/budget.go` leaves its continue open.
- The cell fold lives in `internal/dobbyengine` beside `autonomycells.go`, because the import allowlist of `internal/hubreconcile` admits `internal/dobbyengine` and `internal/configreg` but not `internal/stopclass`.
- `pattern/PATTERN-autonomy-table.md` says an unread level answers the `halts` cell and that run machinery has no row.

## To check by hand

- The per-worktree drift carry is not built: a worktree-tracked `drift.yaml` carry with its own tracked marker, which covers the mid-merge, forked-pair and new-worktree cases, is absent.
  Drift is registered hub-wide, so no hub worktree has a tracked `drift.yaml` layer to carry, and `internal/fabricengine` and `internal/fabriclayout` do not change.
  Check that no hub keeps a tracked `drift.yaml` with `judge_ask_parent: false`.
- The reconcile notice names the hold and the Slack post on an operator-only step, and names no user note on the board, since no code in this change writes one.
  Check that the notice text is acceptable without it.
- The change adds tests in `internal/stopclass`, `internal/dobbyengine`, `internal/driftengine`, `internal/loomengine`, `internal/hubreconcile` and `internal/configreg` for the levels, the fold, the carries and the notice; run them with the repository's gate.

## Merge danger

The door is one-way because reverting the landing commit does not undo the `internal/hubreconcile` walk's rewrites of hubs' beam, drift and profile files and of tasks' `run_settings`, which drop `off` and an explicit `drift.judge_ask_parent: false`.
The hub's config files keep the rewritten values after a revert.

**Door:** one-way
**Blast radius:** hubreconcile
