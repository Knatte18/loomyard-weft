# Ahead-Check takes the plan-ahead verdict; entries carry ahead_of

## What changes

The jacquard recipe gains an `Ahead-Check` row between `Record-Seed` and `Drift-Baseline`.
Before any plan is written, it decides whether the run plans now, ahead of the dependencies it waits on, or waits for them to land.

- **On entry**, a plan-ahead record that holds a verdict is removed whole, with the snapshots and the verdict file, and the entry's `ahead_of` is cleared.
  A record holding only the first yield's time is a re-call after a yield and is kept.
- **Every dependency landed:** no record is written and the row is Done.
  A dependency counts as landed once the dependency reader no longer lists it as pending.
- **A dependency that no longer counts as planned** gives the verdict `wait` at once, with no session.
  It counts as planned while its status names a row its recipe reaches on the `on_done` path from the row whose `approve_seam` is `plan`, and its entry carries no `ahead_of`.
- **Otherwise each unlanded dependency is snapshotted** into `_lym/loom/ahead/<slug>/`: its decision record and its top-level plan files, read from its records branch.
  The read takes the local tip while the dependency's pair stands on a worktree here, and origin's tip otherwise.
  A tip that cannot be read is Stuck, with the way forward `lym fabric pull` in the prime worktree, then `lym loom resume`.
- **A snapshot plan without `approved: true`** makes the row yield and record the first yield's time.
  Once `tapestry.plan_ahead.snapshot_wait_min` has passed since then, the verdict is `wait` with the reason `snapshot plan not approved`.
- **Otherwise one check session** runs from the new `loom-template-ahead-check` stencil on `tapestry.plan_ahead.check_model`.
  It reads the run's own record and every snapshot, and writes `ahead` or `wait` with one reason per dependency to `_lym/loom/ahead-verdict.yaml`.
  A gate holds its handoff until the file parses.
- **Every verdict** is written to `_lym/loom/plan-ahead.json` with each snapshot's source tip and reason.
  The entry's `ahead_of` is set to the unlanded dependencies.

### The plan-ahead record

`loomshed.PlanAheadRecord` holds the dependencies, each snapshot's source tip, the verdict and its reasons, and the first yield's time.
It also declares the park mark, merged tip, realigned mark, merged mark and settled mark that the following rows write.
`ReadPlanAhead` and `UpdatePlanAhead` are its one parser, over `state.ReadJSON` and `state.UpdateJSON`, so an unknown key survives a rewrite.
The verdict file is agent-written, so `ParseAheadVerdict` is strict.
`pattern/PATTERN-sole-parsers.md` lists both formats.

### Settings

`tapestry.yaml` gains a `plan_ahead` area:

- `check_model`, default `""`, which takes `tapestry.plan.reviewer_model`, or its first entry when that is a list.
- `snapshot_wait_min`, default 60.

The row names both keys in its recipe config and reads them through the setting lookup at every call.
Both the config load and the row refuse a wait below 1, naming the key in full through `configengine.KeyName`.

### `ahead_of` on entries

`boardengine.Task` gains `ahead_of`.

- **Setter:** `Board.SetAheadOf` is its own setter. It pulls, commits and pushes before it returns, as a landing's done mark does, and never goes through `SetRunStatus`.
- **Writes:** it writes nothing when the list is unchanged, and it refuses a non-empty list on an entry whose status is not a run status.
- **Clearing:** an entry whose status is not a run status holds no `ahead_of`. Cancel, discard and landing therefore clear it on every path, `normalizeTask` and `Store.SetStatus` included.
- **Carried by every writer:** `ahead_of` joins `replayFields` and `cloneTasks`. A rename rewrites it, removing or pruning an entry strips that entry's slug from it, and upsert payloads refuse it.
- **Rendering:** the README's At cell and the design doc's metadata line show `plans ahead of <slugs>`, or `parked ahead of <slugs>` while the status names `Ahead-Await` or `Dependency-Await`. `boardengine.AheadAwaitRow` and `boardengine.DependencyAwaitRow` declare those two names.

### Fabric

`Topology.PairRecordsSnapshot` reads files and whole directories of a pair's records branch at one tip.
An unreadable tip is an error wrapping `ErrRecordsTipUnreadable`.
An origin tip the records repository lacks is fetched by SHA, writing no ref.

## Design decisions

- **The planned check is built here.** `loomrecipe.PastPlanApproval` walks the dependency's recipe rows, since the row needs it before the start logic that will share it exists.
  This touches `internal/loomrecipe`, which the scope list did not name.
- **No commit seam.** The record, snapshots and verdict file live under loom's durable directory, which the per-transition status commit already commits.
- **`wait` does not park yet.** A `wait` verdict sets the record and `ahead_of`, and the run moves on to `Drift-Baseline` for now.
  The park at `Ahead-Await` is left to the follow-up row. So are the refusal of a goto to `Ahead-Check` once the code branch holds a commit, and the re-call past Run-Shed's respawn cap.
- **One write helper.** `SetStatusPushed`'s pull, commit and push moved into one `writePushed` helper, which `SetAheadOf` shares.
  The refusal text for a status write is unchanged.
- **Superseded risk.** The second open-risk bullet about the bare `Not for now` line is superseded by the later decisions, which cut nothing, and nothing here is built on it.

## Tests

- **Producer, tier0, `internal/loomshed`:** a removed verdict record with every dependency landed, the wait with no session, the Stuck on an unreadable tip with its way forward, the yields and the wait past the snapshot wait, a session verdict with its tips, and a session that is not Done.
  The record keeping an unknown key and the verdict parser's refusals are covered too.
- **Entry and config, tier0:** the entry's construction refusals and the two settings with their defaults and refusals in `internal/shedrecipe`, the `tapestry.plan_ahead` load refusals in `internal/loomengine`, and `PastPlanApproval` in `internal/loomrecipe`.
- **Board, tier0, `internal/boardengine`:** the At cell and metadata line for planning and parked runs, clearing on a nil and a `done` status, another writer keeping the field, the setter, and a replayed local set onto a moved origin.
- **Tier1:** `PairRecordsSnapshot` over a forged hub for a local tip, an origin tip and an absent pair, and the real wiring for the dependency reader, the snapshot and the mark.

## Merge danger

**Door:** one-way
**Blast radius:** loom
