```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens, running each changed function and branch on concrete inputs.

**List: function or branch, the case I ran, result**

`internal/sandboxhub/devbuild.go`
- `RefuseDevBuild`
  - Empty channel or production channel: returns nil. Correct.
  - Dev build in a listed and recorded hub: returns nil. Correct.
  - Dev build in an unlisted hub: refusal with no cause. Correct.
  - Dev build with an unreadable `creel.yaml`: refusal with the cause wrapped. Correct.
- `devBuildMayWrite`
  - Empty checkout: refused, and the message names the rebuild. Correct.
  - Checkout since removed: `NamedWorktree` needs no directory, so the hub's list still reads. Correct.
  - Checkout in a task worktree: its parent directory is the hub. Correct.
  - Plain clone outside a hub: the creel config falls back to the template, which lists no hub, so refused. Correct.
  - The build's own hub, even when it lists itself: refused. Correct.
  - Target with no readable shortname: refused. Correct.
  - Second clone of a listed hub, or a listed hub the machine record lacks: refused with the cause. Correct.
  - Checkout path that goes through a symlink outside the hub: wrong result (finding 2).
- `liesUnder` and `resolvedPath`
  - Path equal to the root: false. Correct.
  - Sibling path (`..`): false. Correct.
  - Root that does not exist: compared as a cleaned path. Correct.
- `DevBuildLeaves`: called twice for one hub, returns true both times and warns once. Correct.
- `recordedAt`, `sandboxesOfHub`, `mayWrite`: same results as before the split. Correct.

`internal/hubreconcile`, `internal/hubgeom`
- `ensure`, walk and pair call in an unlisted hub: returns nil before the lock directory is made. Correct.
- `ensure` with a current stamp: returns early, with nothing owed. Correct.
- `BoardHoldsConfig` and `MarkReinterpretationsOnFirstWrite`: an empty board gets the markers, a board with one config file gets none. Correct.
- `ReconcileCellNames`: cells not carried in a dev build give the refusal; current cells give nil. Correct.

`internal/fabriccli`
- `healHubWideConfig`
  - Dev refusal: `skipDetail` set, exit 0. Correct.
  - Write error, commit error before the write, commit error after the write, skipped pull, push error: each gives the same outcome as the old inline code. Correct.
- `CloneAndWire`
  - Dev build joining an unlisted hub that holds config: no config written, the empty commit does nothing. Correct.
  - Dev build creating a new hub that is not its sandbox: incomplete config (finding 1).
- `writeCloneHubConfig`: a failure part-way returns the error, and `AbandonSeededClone` still runs. Correct.

The verbs, the seeding and the stamp
- `beam start` and `beam start-goal`: only location reads run before the check. Correct.
- `adopt`: `--archives` only reads and is not refused; every other form is refused before its deps are built. Correct.
- `adopt check`: refused before its deps are built. Correct.
- `runStart`
  - No live hub: no refusal, goes on as before. Correct.
  - One of two hubs is not a sandbox: refused before any pull. Correct.
  - Unknown shortname: the earlier lookup error still comes first. Correct.
- `config reconcile --layer default`: a dry run is not refused, an apply is refused before the write. Correct.
- `stencil sync`: refused before `ForceRefresh`. Correct.
- `seedStencilsAt`: returns before any write. Correct.
- `tools/deploy` `run(dev)`
  - Path with a space: the single quotes hold. Correct.
  - Path with an apostrophe: wrong (finding 3).

**Findings**

1. **MEDIUM, `design`, `internal/fabriccli/clone.go:75`** (with the `hubreconcile.Ensure` call at line 146)
   - Summary: a dev build that clones a new hub that is not its sandbox leaves a hub where strict config loads fail.
   - Trace:
     - The board holds no config, so `leaveConfig` is false and `writeCloneHubConfig` writes the hub-wide modules only.
     - `ReconcileAll` is called with a board dir, so it takes the sparse path and creates no base for the per-worktree modules.
     - `Ensure`, which used to seed those repo defaults, now returns nil through `DevBuildLeaves` (`internal/hubreconcile/walk.go:59`).
     - `beam.yaml` and `loom.yaml` are therefore absent from the board. `configengine.load` returns `missingBaseError` for a strict load with no base (`internal/configengine/config.go`, the `!hasBase` branch).
     - `dobbyengine.LoadConfig` loads strictly (`internal/dobbyengine/config.go:260`), and `loadResolved` in `internal/loomengine/arras.go:385` does too. `lym view` and the batten dobby reads call the first.
   - The clone still reports success. Later dev-build runs never repair the hub, because their walk is skipped as well.
   - This contradicts the comment at `clone.go:74`, "no verb runs in it without its first config". `internal/fabriccli/doc.go` states the gap but not that it breaks these loads.
   - The same call also logs "nothing was reconciled, so the hub's config, stencils and specs stay as they stand", right after this clone wrote and pushed the hub-wide config.
   - Fix: for a new hub, seed the per-worktree repo defaults in the clone too, or refuse the clone of a new hub that is not a sandbox.

2. **LOW, `design`, `tools/deploy/main.go:50`** (used at `internal/sandboxhub/devbuild.go:71`)
   - Summary: `Checkout` is stamped without resolving symlinks, and the decision takes the hub from its parent directory.
   - Trace:
     - With `~/ly` linked to `<hub>/ly`, running `./deploy-dev` from `~/ly` can compile under the `$PWD` spelling. `devbin.RepoRoot` takes the root from `runtime.Caller`, so the stamp can read `~/ly`.
     - `NamedWorktree(~, "ly")` then gives `~` as the hub. Its creel config falls back to the template, so every listed sandbox is refused, with no cause in the message.
     - On a hub anchored in a subdirectory the harden root is wrong too, since no anchor is found and it falls back to `.`.
   - It fails on the safe side. I did not run it; the `$PWD` step rests on how Go reports the working directory.
   - Fix: resolve the root with `filepath.EvalSymlinks` before stamping, or pass `resolvedPath(checkout)` to `NamedWorktree`.

3. **NIT, `design`, `tools/deploy/main.go:49-50`**
   - Summary: a checkout path that holds an apostrophe breaks the single-quoted `-X` value, so `go build` rejects the flags and `./deploy-dev` fails there, where it worked before.
   - I did not run it; it rests on Go's flag quoting having no escape inside quotes.
   - Fix: use double quotes when the path holds an apostrophe.

**Tool calls (2 messages, 3 calls)**
- `internal/configsync`, `configengine.Load` and the `configreg` rows: my context lacked what a clone's `ReconcileAll` writes and which modules load strictly.
- `beamcli.runVerb`, `logger.Warn` and `ResolveBattenPrime`: my context lacked what runs before the `start-goal` refusal and where the warning goes.
- `dobbyengine.LoadConfig`, `loomengine.loadResolved`, the absent-base branch of `configengine.load` and the callers: needed to confirm finding 1.

I created no throwaway repository.
