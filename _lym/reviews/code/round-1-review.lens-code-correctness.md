```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `updateRecord.refusal`:
  - nil `Refused` returns `""`. Correct.
  - A build listed second returns that build's own cause. Correct.
- `updateRecord.refuse`:
  - Empty list: appends. Correct.
  - Build already listed: removed, then appended with the new cause as newest. Correct.
  - 9th distinct build: `excess` is 1, so the oldest is dropped and the length stays at 8. Correct.
- `updateRefusal`:
  - Build in the list: returns its cause with a zero `until`. Correct.
  - Build not listed, within the bound: unchanged path. Correct.
- `begin`, `CreateTemp` failure (install dir absent):
  - `closeAt(now+5m)` is scheduled and the refusal is returned.
  - `requestUpdate` then calls `refuseRuns`, and the connection closes after 5m.
  - The record is unchanged, so the next connection's `begin` sends the update again. Correct.
- `await` → `swap`, failed rename of own binary to previous: `swap` returns the refusal and `retryAt`. `await` releases provisions, `giveUp` sends the refusal, then `closeAt(retryAt)` runs with wait ≈ 5m. Correct.
- `swap`, failed rename of the new binary into place:
  - Own binary is restored from previous, and `retryAt` is returned. Correct.
  - If the restore also fails, the runner binary is missing. That path predates this diff and is out of scope.
- `swap`, probe failure:
  - The build is recorded through `refuse` and `retryAt` is zero, so the connection stays open with runs refused. This matches the doc comment.
  - Exception: the `chmod` branch of `probe` (see finding 3).
- `swap`, success: returns zero `retryAt`. Correct.
- `restorePrevious` with a previous binary present: records through `refuse`. Correct. With none present, it records nothing (the test covers this). Correct.
- `closeAt` when the connection has already ended: the `ctx.Done` arm fires and nothing leaks. Correct.
- `decodeFarmTierParallel`:
  - nil entries give an empty map. Correct.
  - `{septim: {tier1: 16, tier2: "8"}}` gives the counts. Correct.
  - `{septim: {}}`: the farm is left out silently. Correct.
  - `{septim: {tier1: 0}}`: refused, naming `.septim.tier1`. Correct.
  - Old shape `{tier1: 8}`: refused, but the example key it gives is wrong (finding 2).
  - `{septim: null}`: refused with value `"null"`. Acceptable.
- Stacked load, hub file plus machine layer for the same farm: incorrect (finding 1).
- `--set farm.tier_parallel.septim.tier1=8`: the shape walks Entries → Entries → single value, and the scalar gets an int tag. Correct.
- `farmTierRun`:
  - Machine `"septim"` with an entry: takes the count. Correct.
  - Machine `"octavia"`, or `""` from a farm that names none: indexing the nil inner map returns not-named, so the thread count applies. Correct.
- `placed` → `farmMachine` from `view.machine`, threaded through `runGreenAware` → `runFarm` → `farmTierRun`. Correct.

**Findings**

1. MEDIUM, design. `internal/gateslot/config.go:229`, `internal/gateslot/config.go:199` (`FarmTierParallelKey` is an open map).
   A machine-layer override of one tier's count on a farm now wipes the hub file's other tier counts for that farm.
   - Evidence: `internal/yamlengine/layers.go:39` says "Each key at a declared openMaps path … is carried whole".
   - Before this diff, each tier key was a whole unit, so a machine `tier1: 16` over a hub `{tier1: 8, tier2: 4}` kept `tier2: 4`.
   - Now the farm machine is the open-map entry. A machine `{septim: {tier1: 16}}` replaces the hub's `{septim: {tier1: 8, tier2: 4}}` whole, so `tier2` silently falls back to the farm's thread count.
   - This contradicts "it takes a machine override" for a count, as stated in `docs/gate-farm.md` and `template.yaml`.

2. MEDIUM, design. `internal/gateslot/config.go:476-482`.
   The refusal of an old-shape entry names a wrong example key.
   - `farmKey` is built from the entry's key, which in the old shape is a tier name. So `{tier1: 8}` yields "…such as gate.farm.tier_parallel.tier1.tier1", which presents `tier1` as the farm machine's name.
   - This message is the only migration guidance for the old shape, and `internal/gateslot/config_test.go:381` pins the misleading text.
   - The example should use a placeholder such as `&lt;farm machine&gt;.&lt;tier&gt;`.

3. LOW, design. `internal/farmserve/update.go:401-402` against `internal/farmserve/update.go:446-447`.
   The changed `swap` doc says "A refusal whose cause lies on the farm machine is not [recorded for good]", but one such refusal is.
   - `probe`'s `os.Chmod` failure is a farm-machine filesystem cause.
   - It returns through the probe-failure branch, which `swap` records for good with `refusedWayForward`. That build is then refused until the caller's build changes, rather than retried after `updateRetryAfter`.

**Tool calls**

1. grep of `internal/yamlengine` and `internal/configengine` for the shape and stacking code: the manifest lacked how open maps merge across layers.
2. Read the `Merge`, `ShapeOf` and `SetSparse` docs in `internal/yamlengine`: needed to confirm open-map entries are carried whole when layers stack.
3. Read the `Shape` type in `internal/yamlengine/set.go` and grepped tests for nested shapes: needed to see how a nested map shape reaches a set key.
4. Read `internal/yamlengine/set.go:455-560`: needed to trace `--set farm.tier_parallel.&lt;m&gt;.&lt;tier&gt;` through the shape walk.
5. grep for where a farm's Hello names its machine: needed to check where `farmView.machine` comes from. It did not settle the source.

I created no throwaway repositories.
