```yaml
lens: way-forward
outcome: reported
```

Five findings: two MEDIUM next steps that can't succeed, three LOW.

1. **MEDIUM, Card 6 / D2 (an unparseable old file):** when the pass fails to parse a worktree or hub `tapestry.yaml`, the refusal sends the operator to a command Card 7 now refuses.
   - The pass returns a `*FileError` carrying the old module name. That name is `tapestry`, which is no longer registered.
   - `hubreconcile`'s `worktreeErrorFor` copies that name into `WorktreeError.Module`.
   - `WorktreeError.Error` then renders `fix <file> (or run "lym config tapestry --layer default" ...)` or `(or run "lym config tapestry" on it)` (`internal/hubreconcile/hubreconcile.go:110,112`).
   - Card 7's `configreg.CheckModuleName` refuses `lym config tapestry`, so the named step fails. Only "fix the file" still works.
   - Fix: Card 6 should report a retired module's file error with an empty `Module`, which makes `WorktreeError.Error` name the file alone (`hubreconcile.go:107-108`). Or it should report the owning module. Card 6 or Card 8 should say which.

2. **MEDIUM, Card 4 / D6 (`perchHardCap` hard-cap raise):** the card routes the discussion perch's raise through `MotifConfigSpec` by perch. When the cap comes from the run-wide key, the raise it prints names a key `motif` lacks.
   - The template's `discussion.hard_max_bounces` is 0 (`internal/loomengine/template.yaml:17`), so by default `caps.HardKey` is `review.hard_max_bounces`.
   - `reviewbudget.Route(dirs, MotifConfigSpec, "review.hard_max_bounces")` then renders `run "lym config motif --layer default --set review.hard_max_bounces=<n>"` (`internal/reviewbudget/reviewbudget.go:117,122`).
   - That set is refused, because `review.hard_max_bounces` is not a key of the `motif` template.
   - Today the owner is picked by the key, not the perch (`internal/loomcli/circling.go:463-466`, `caps.HardKey == reviewbudget.HardKey("plan")`).
   - Fix: the card should say the owner is `MotifConfigSpec` only when `caps.HardKey == reviewbudget.HardKey("discussion")`, and the loom spec otherwise. It should also add a `TestPerchHardCap` row on the discussion perch with the default 0 cap, asserting the raise names `loom.review.hard_max_bounces`.

3. **LOW, Card 2 / D5 (`Set` refusal of a moved-away key):** the way forward, `run "lym config <new module> --set <new path>=<value>"`, drops the `--layer` the refused write used.
   - The existing moved-key refusal keeps it: `--layer %s` (`internal/configengine/set.go:70`).
   - Following the step after `lym config loom --layer default --set discussion.x=…` from the prime writes the prime's worktree `motif.yaml`, not the hub default. After `--layer local`, it writes the tracked worktree file instead of the local override.
   - Fix: render `lym config <new module> --layer <layer> --set …`, as `movedKeyError`'s caller does.

4. **LOW, Card 2 / D5 (`ValidateLocal` refusal):** the way forward is always `run "lym config reconcile --apply" in this worktree`. That only helps a file that already holds the old key.
   - `ValidateLocal` also judges a write that has not landed yet: the `lym config loom --layer local` editor save (`editLocal` → `configengine.Edit`).
   - The save is refused and the file is left as it was, so a reconcile then finds nothing to move and the value is never set.
   - Fix: name both steps, reconcile for a file that holds the old key and `lym config motif --layer local --set <new path>=<value>` for a new value.

5. **LOW, Card 6 / D3 (`RemoveRetiredStubs` in the same call that writes the stub):** a hub `tapestry.yaml` that still holds values gets its stub and loses it in one `--layer default --apply`.
   - The pass writes the stub, then the removal step takes it at once. Card 7's second subtest pins exactly this.
   - The results then list `_lym/config/tapestry.yaml` twice: once as stubbed and once as removed.
   - `reconcileDefaultLayer` appends every result's `ChangedFilesRel()` to `written` with no de-duplication (`internal/configcli/hubwide.go:236-238`). Card 8's de-duplication covers only the walk's lists.
   - Fix: Card 6 should report the stub-then-remove as one removal result, or Card 7 should de-duplicate `written`, so the commit list holds the path once.

Tool calls made beyond my context:
- Read `WorktreeError.Error` (`internal/hubreconcile/hubreconcile.go:103-113`), to learn which way forward a reconcile failure names for a file's module; my context held only `worktreeErrorFor`.
- Read `reviewbudget.Route` and `holdingLayer` (`internal/reviewbudget/reviewbudget.go:101-140`), to learn how a hard-cap raise names its module and key; my context held only the call site in `perchHardCap`.
