# Read per-task settings up the project chain; resolve account rows

A task's per-task beam settings (`beam.autonomy`, `beam.plan_ahead`, `beam.account` and the rest of `beamsetting.TaskKeys`) are now looked up through the board's project links instead of through `hubgeom.ParentOf`.
Batten and adopt resolve `beam.account` through that lookup when they make a task worktree, and write the worktree's account row there.
The board's README and `lym board list --text` show each entry's account.

## What changes

- **One chain, built from the board.**
  `hubgeom.TaskSettingChain` lists places nearest first: the entry, its project, up to the root, then the prime.
  The board is read once per chain, never once per key.
  `dobbyengine.TaskSettingChain` now holds `Places`, each carrying its worktree anchor and, for a task, note or plain project, its entry's `run_settings` and `account`.
  `dobbyengine.LookupPlanAhead` no longer reads `run_settings` on its own, since the entry is the chain's first place.
- **How a place is read.**
  A task with a worktree on this machine reads that worktree's files first, for every per-task key but `beam.account`.
  A task, note or plain project then reads its entry: `run_settings` `beam.<key>`, or the `account` field for `beam.account`.
  A beam, open or done, reads its worktree's files when the worktree is on this machine and is passed over otherwise; its entry is never read.
  The prime reads its worktree files, and the template decides when no place sets the key.
- **`beam.account` on an absent beam.**
  Where a value is applied (worktree creation, a launch), a chain reaching a beam whose worktree is not on this machine stops with an error naming the beam and the ways forward:
  set `account` on the task's own entry, or make the beam's worktree on this machine.
  A read-only engine build and `--text` show the value as unresolved and go on.
- **Edge cases.**
  A slug the board lacks, such as an adopted worktree with no entry, keeps the `ParentOf` walk.
  A project-link loop, or a link to a slug the board lacks, ends the walk at the prime.
  A task moved to another project reads the new project's chain, while `ParentOf` still lands it on its recorded parent.
- **Plain projects take `run_settings`.**
  `boardengine` accepted none on a project; it now accepts the per-task beam keys other than `account`, which member tasks inherit.
  Any other module or key is refused naming the per-task keys.
  A beam project carries neither `account` nor `run_settings`, since its settings live in its `beam.yaml`.
  `checkTaskSetting` still checks every per-task value wherever it is read.
- **Account row at worktree creation.**
  `battencli.PickWorktreeAccount` is replaced by `ResolveWorktreeAccount`, called from batten's wiring and from adopt.
  It runs whatever the number of registered accounts, and its refusals stop the run's Worktree-Create row with the ways forward instead of logging a warning.
  The refusals are an unregistered number, a number whose directory is missing or holds no login, and a chain that reaches an absent beam.
  A rebuild of an existing pair keeps its row.
  A new worktree drops any row its slug still holds and writes a fresh one from the entry's current value.
  The pair teardown (`pairteardown`) drops the removed pair's row; a failed drop is logged and does not fail the teardown.
  `shuttleengine.AccountKeeper` gains `HeldAccount`, which reads a worktree's row without writing.
- **Takeover.**
  A worktree's account is machine-local.
  Adopt on the machine that takes a worktree over resolves the entry's value afresh among that machine's registered numbers.
- **Dobby tick.**
  The dobby builds each tick's setting chains and autonomy levels from one board reading per tick, dropped when the next tick starts.
  A level read between ticks may be one tick old.
- **Board account column.**
  The README gains an `account` column: each task's, note's and plain project's own value, the root row's prime value, and each beam's own value under `hubgeom.BeamModes`' rule.
  A beam absent on the rendering machine shows none.
  `lym board list --text` shows the resolved value, marked inherited when it comes from above.
  For a task whose worktree on this machine has a row, it also shows the row's account when that differs from the resolved value or the row says `auto`.
- **Docs.**
  `docs/reference/claude-accounts.md` is rewritten for numbered directories, the three values, inheritance up the project chain, the `auto` pick, the fixed-account wait and the limit rule.
  `pattern/PATTERN-config-layers.md` describes the project chain and drops "No board field carries a per-task beam setting".
  The README's board fields name `account`, and the heddle glossary gains an `account` line.

## Design decisions

- The chain is the project tree itself.
  The old worktree chain is the part of it whose projects have worktrees, so callers keep one lookup and one builder.
- `beam.account` is read from an entry's `account` field and never from a worktree file for a task, so a row always follows the board's current value.
- A row is written once, at creation, so `auto` picks when the run spawns and a fixed value holds for the worktree's life.
  A worktree with no row resolves the same way at its next launch, so worktrees made earlier move onto rows.

## Check by hand

- The dobby's board reading in a tick: confirm the chain and level reads of all runs in a tick share the one board reading and do not reread the board per run (`internal/beamcli/dobbydeps.go`, `tickBoard`).
- On a machine with numbered accounts, make a task under a project whose `account` is `auto`, then a task with a fixed number; check each row, then `lym board list --text` for the inherited mark and the row's account.
- Point an entry at an unregistered number and at a number with no `~/.claude-account<n>`; confirm each stops worktree creation with the way forward named.

## Merge danger

**Door:** one-way
**Blast radius:** board
