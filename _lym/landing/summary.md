# Make the prime's beam.yaml the hub value of per-task beam settings

The per-task beam settings (`pull_request`, `land_notice`, `autonomy`, `run_watch`, `window_placement`)
no longer read the hub's default `beam.yaml`.
A task takes the value of its own worktree, else of the nearest worktree above it up to the prime, else the template's.
The prime tops every chain, so the default file only decided keys the prime left unset,
and it was a second place that looked hub-wide.

## What changes

- `hubreconcile`'s walk moves each per-task value the default file still holds into the prime's `beam.yaml`,
  where the prime leaves the key unset.
  It commits the prime first, then drops the key from the default file.
  Where the prime already sets the key, the default value is only dropped.
  The hub's orch gets a `[reconcile notice]` line for each setting moved, dropped or kept.
- A value its key does not take, an envsource marker included, stays in the default file if the prime leaves the key unset.
  It decides no task, and its notice line gives the way forward.
- A prime mid-merge leaves both files as they are.
  So does a prime `beam.yaml` with uncommitted, staged or untracked changes.
  Both leave the build stamp stale, so a later verb retries.
  Until the move succeeds, a value only the default file holds decides no task, so the template's applies.
- `lym config beam --layer default` refuses a `--set` of a per-task key, whatever its value,
  and an editor save that adds or changes one.
  The refusal names a set in the prime's worktree.
- Seeding the default `beam.yaml` from the prime leaves these keys out.
- The board files label an inherited value that no worktree sets `default`, where they said `hub-wide`.
- Refusal and notice texts that pointed at `--layer default --set pull_request=…` now point at the prime's worktree.

## Design decisions

- The move is a walk step that runs on every walk, not a `configreg.Reinterpretation`.
  A reinterpretation rewrites only the hub base file behind a once-per-hub marker, and this step must commit the prime first.
  `pattern/PATTERN-config-layers.md` records the exception.
- Which keys the default file refuses is declared as `configreg.Module.DefaultDenied`.
- `beam.max_runs` keeps reading the default file.
  Each worktree's own config stack reads it and the prime's file reaches no beam's stack,
  so the default file is the one place that sets it for every worktree.
- `beam.hub_max_runs` is unchanged.
- To support the move, `fabricengine` gains `RecordsFileUncommitted` and `UnstageRecords`,
  and `gitrepo` gains `UnstagePaths`.
  The pinned list in `cmd/lym/gitrepoboundary_test.go` takes the new method.

## To check by hand

- **Other machines can lose a moved value for a while** (`internal/hubreconcile/beamdefaults.go`, `walk.go`).
  This is open.
  The prime commit and the commit that drops the key from the default file are pushed separately, in no fixed order.
  A machine running this change resolves the template's value until its prime has the move commit,
  whether or not it has the drop.
  An older build loses the value only once it has the drop without the prime commit.
- **A kept value may still fail a config load** (`internal/dobbyengine/config.go`, `hubdefaults.go`).
  `LoadConfig` validates the resolved stack, which still includes the default file.
  A refused value left there can therefore fail the load where no worktree file overrides it,
  although the per-task lookup ignores it.
- **Moved values keep their meaning** (`internal/dobbyengine/hubdefaults.go`).
  `MoveHubDefaultsToPrime` writes accepted values through `fmt.Sprint` under the template's type.
  Check that no value a key accepts reads differently after the move.
- **The move commit takes no operator edit** (`internal/hubreconcile/beamdefaults.go`).
  Check that the uncommitted-changes check covers the prime's `beam.yaml` before it is written and committed.
- **Skip and failure paths** (`internal/hubreconcile/ensure_integration_test.go`).
  Check that the tests cover mid-merge, uncommitted and untracked files, a rejected commit,
  and a hub-wide write that fails after the prime commit.
- **Editor and set refusals** (`internal/configcli/configcli_test.go`).
  Check that the rows cover the writes that must pass on a default file still holding a per-task key:
  a set of another key, and an editor save that keeps the old value.
- **Reinterpretation rule text** (`pattern/PATTERN-config-layers.md`).
  Check that the `Config reinterpretation` rule line and the per-task section agree on the unmarked walk step.

## Merge danger

**Door:** one-way
**Blast radius:** config

A revert does not undo the move: the walk commits and pushes the prime's `beam.yaml` and the default file's drop.
On every machine running this change, a value only the default file held resolves as the template's
until that machine's prime has the move commit.
This includes the walking machine while its move is held back or has failed.
An older build still reads the default file until its board checkout holds the drop.
For settings such as `autonomy` and `pull_request`, resolving the template's value changes how a task runs and lands.
