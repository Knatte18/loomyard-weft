# The prime's beam.yaml holds the hub's per-task beam settings

The per-task beam settings, `beam.pull_request`, `beam.land_notice`, `beam.autonomy`, `beam.run_watch` and `beam.window_placement`, used to resolve from the task's worktree up to the prime, then from the hub's default `beam.yaml` in the Bolt checkout, then from the template.
The prime always tops the chain, so the hub default only decided a key the prime left unset, and the operator had two files that both looked hub-wide.
Now the chain ends at the prime and then the template: the prime's own value is the hub's.

## What changes

- **Lookup.** `dobbyengine.LookupWithSource` reads only the chain's worktrees and then the template.
  `TaskSettingChain` loses its `Board` field, and `HubWideSource` becomes `TemplateSource`.
- **Settings table.** A value no worktree sets is shown as `(default)` instead of `(hub-wide)`, so the P0 row reads as the hub's value.
- **Writes to the hub default.** `configreg.Module.DefaultDenied` names the keys a per-worktree module's repo default never decides; beam names its per-task keys.
  `lym config beam --layer default` refuses a `--set` or an editor save that sets one, and the refusal names `lym config beam --set <key>=<value>` from the prime's worktree.
  A write of any other key passes, even on a file that still holds a per-task key, and `--unset` of one passes too.
- **Seeding.** A seed of an absent hub default from the prime's copy leaves the per-task keys out.
- **Reconcile.** Inside the hub-wide write, the walk moves each per-task setting the hub default still holds into the prime's own `beam.yaml`, where the prime's worktree file leaves the key unset.
  It commits that file in the prime first, then drops every per-task key from the hub default in the hub-wide commit, and the orch's reconcile notice names each move or drop.
  The prime's local file is one machine's alone, so it does not count as the prime setting the key.
- **Ways forward.** The refusals and notes that told the operator to set `pull_request` with `--layer default` from the prime now name the prime's worktree.

## Design decisions

- **`beam.max_runs` keeps the hub default.** It is a worktree-wide key: each worktree's own stack reads it, and the prime's file never reaches a beam's stack.
  The hub default is the one place that sets every worktree's cap at once, so dropping it would remove that setting with no replacement.
  `beam.hub_max_runs` is unchanged.
- **The move is a walk step, not a `configreg.Reinterpretation`.** A reinterpretation rewrites only the hub base file behind a once-per-hub marker.
  This move must commit the prime's file before the hub default drops the value, so a failure leaves the value in both files, never in neither.
  The step needs no marker: once the hub default holds no per-task key it finds nothing, and a value left in both files is only dropped on the next walk.
  The PATTERN background for config layers now describes the step, and the commit records the departure from the reinterpretation rule.
- **A prime mid-merge** leaves both files as they are; the walk's own prime step already leaves the build stamp stale then, so the next walk moves them.

## Tests

- `TestLookupTaskSettings` and its refusal test now run over worktree chains alone.
  The cases that pinned the hub default deciding are gone.
- `TestMoveHubDefaultsToPrime` pins the move, the drop when the prime sets the key, the prime's local file not counting, and a key with no value.
- `TestEnsure_MovesTheBoardsPerTaskBeamSettingsIntoThePrime` walks a real hub: the prime gets one commit holding the moved value, the hub default keeps only `max_runs`, the notice names both settings, and a second walk commits nothing.
- `TestDispatchLayers` gains the refused `--set`, the refused editor save and an allowed `max_runs` write on `--layer default`.
- `TestReconcileHubWideAt_SeedsFromHubPrimeOrTemplate` gains two prime seeds of the beam default.
- `TestBeamModes` keeps a `pull_request` in the hub default and now expects the root to show the template's `review`.

## Merge danger

**Door:** one-way
**Blast radius:** config

The first walk after this build rewrites a hub's files: it commits moved values into the prime's `beam.yaml` and drops them from the hub default.
A revert of the landing commit does not put them back.
Until each machine runs this build, an older build still reads the hub default for a key the prime leaves unset.
After the move, that build finds the value in the prime instead, so the value it resolves stays the same.
