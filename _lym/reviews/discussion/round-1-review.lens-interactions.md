```yaml
lens: interactions
outcome: reported
```

Task: interactions lens over the decision record's decisions, constraints and acceptance criteria.

**Pairs checked**
- D1 × D2 (flat `loom.discussion_*` names come out of `loom`'s table and go into `motif`'s cross-module table): held.
- D1 × D5 (once `loom` drops the flat names, its load no longer refuses them, so a stray one only warns): held, and consistent with D5.
- D2 × D2 (one table entry per whole area against "an old value whose new path is set is dropped"): **broken**, F2.
- D2 × Constraint "new modules' hub base files" (when the seed runs relative to the cross-module pass): **broken**, F3.
- D2 × D3 (the pass empties the old files and D3 removes or stubs them): held. The stub's remover command is wrong, F1.
- D2 × D4 (the same table, with "new path wins", in files and in memory): held.
- D3 × D5 (the reconcile command the default-layer warning names, and the stub's remover): **broken**, F1.
- D3 × Constraint "version skew" (the stub keeps an older build's `tapestry` load from failing): held.
- D4 × D5 (an in-memory move in `PrepareRunSettings` against refusing an old name on a `run_settings` write): **broken**, F4.
- D4 × `ReinterpretJacquardBlocks` ordering (the block move in `ReconcileHubWideAt` runs before the reinterpretations, `walk.go:261` then `277`): held.
- D4 × Constraint "`PATTERN-config-layers`: the move runs only in `configsync` and `hubreconcile`": **broken**, F5.
- D1 × D6 (`loomengine`'s plan-key refusal names `jacquard`): held.
- AC1 (walk test) × D2: the assertion "a value already set at the new path wins" has no new-path value in the fixture. Folded into F2.
- AC2 × D2/D5 (the pass runs in `lym config reconcile --apply`, which runs `ReconcileAll` on worktree and local files): held.
- AC3 (`configreg` test) × D4/D5: **broken**, F4.
- AC4 (`configengine` case) × D5: held for local and worktree. The default-layer wording is F1.

**Findings**

F1 — MEDIUM, consistency. Location: `decision-record.md` D3 ("Only the operator's `lym config reconcile --apply` removes that stub"), D5 (the default-layer warning "naming `lym config reconcile --apply`") and D5's Bound.
The hub stub and every default-layer file are reached only by `lym config reconcile --layer default --apply` from the prime. Plain `lym config reconcile --apply` runs `ReconcileAll` over the worktree's own files and never touches the board dir.
D3 therefore names a command that never removes the stub. D5's warning text and its bound list a command that never moves a default-layer value.
Evidence:
- `internal/configcli/configcli.go:590-596` (`--layer default` goes to `reconcileDefaultLayer`; without it, `ReconcileAll`)
- `internal/configcli/hubwide.go:200-231`
- `internal/configengine/config.go:342-345` (today's default-layer warning names `--layer default --apply` from the prime)

F2 — MEDIUM, design. Location: D2 (the `motif` table maps `loom.discussion` to `motif.discussion` as one entry; the `jacquard` table moves "every key of `tapestry` to the same path"), and AC1's "a value already set at the new path wins".
`yamlengine.MoveKeys` judges "new path already held" per table entry, so a whole-area entry drops the entire old area once the new area holds any key.
Counterexample: after the walk, `motif.yaml` holds `discussion.reviewer_fan`. An older build then writes `discussion.max_bounces` into `loom.yaml`. The next reconcile drops the old `discussion` block, `max_bounces` included, although `motif.discussion.max_bounces` was never set.
The same drop happens to a `tapestry` area such as `plan`. D2 promises a drop only where "the new path holds one", and D5's bound says a stray value "stays ignored until a reconcile moves it". Both decisions fail here.
The record does not say whether entries are per leaf or per area. AC1's fixture holds no value at a new path, so the "new wins" assertion tests nothing.
Evidence:
- `internal/yamlengine/move.go:93-104`
- `decision-record.md` D2, D5 Bound, AC1

F3 — LOW, consistency. Location: D2 ("runs every module's cross-module table over a directory's files before any module's own move or prune pass") against the Constraint bullet "the walk calls `configsync.ReconcileHubWideAt` with `SeedDefaults` on … so `jacquard.yaml` and `motif.yaml` exist in the board dir before the cross-module pass fills them".
The seed runs inside each module's turn of `ReconcileHubWideAt`. If the pass runs ahead of every module turn, as D2 says, the new files are still absent when the pass fills them, so the pass must create them itself. If they were seeded first, as the Constraint says, the pass would not be running ahead of every module's turn.
The two statements fix opposite orders.
Evidence: `internal/configsync/configsync.go:506-530`

F4 — MEDIUM, design. Location: D4 ("`configreg.PrepareRunSettings` at a run's seed and the profiles check" moves old names in memory) against D5 ("a `run_settings` write … holding `tapestry.&lt;key&gt;` or `loom.discussion.&lt;key&gt;` name[s] the new key", that is, refuses), and AC3, which asks both of `PrepareRunSettings`.
The board's `run_settings` write validates through the same function. With D4's move inside `PrepareRunSettings`, a write holding an old name is moved and accepted, not refused, unless the write path refuses before the move. The record names no such split, and AC3 asks the one function to both refuse and accept `tapestry.&lt;key&gt;`.
Evidence:
- `internal/boardcli/runsettings.go:223`
- `internal/boardcli/doc.go:41` ("A payload's `run_settings` is validated by `configreg.PrepareRunSettings` before the store write")
- `internal/battencli/runsettings.go:43-49`
- `internal/battenshed/seamchild.go:152`

F5 — LOW, consistency. Location: Constraints bullet 1 ("the move runs only in `configsync` and `hubreconcile`'s walk") against D4's in-memory move in `configreg.PrepareRunSettings` and the profiles check.
D4 adds a third site that applies the move table, and the Constraint as worded rules it out. Either the Constraint narrows to file writes, or D4 names the exception.
Evidence: `decision-record.md` Constraints bullet 1, D4

Tool calls:
1. Grep for the callers of `PrepareRunSettings`, to learn whether the board's `run_settings` write goes through the function D4 changes; the manifest had only its definition.

No throwaway repository was created.
