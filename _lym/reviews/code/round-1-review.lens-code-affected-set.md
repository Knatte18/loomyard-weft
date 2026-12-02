```yaml
lens: code-affected-set
outcome: reported
```

The task was the code-affected-set lens: find everything outside the touched lines that the diff's changed keys, messages, record shape and signatures force.

**Per change, the set found and whether it is covered:**
- **`updateRecord` shape (`refused`/`cause` → `refused_builds`):**
  - Callers covered: `updateRefusal`, `swap`, `restorePrevious` and the update tests.
  - Package doc covered: `internal/farmserve/doc.go`.
  - `docs/gate-farm.md` covered: it never described the record.
  - Not covered: the `lymdirs.FarmUpdateRecordName` doc (finding 2).
  - Not a reader: `gatecli/farm.go:322` `status["refused"]` is the listener's refused farm, a different record.
- **Update refusal wording (shortcut → retry clause):**
  - Covered: `begin` and both renames in `swap`, plus `doc.go`.
  - Out of scope: other "start the farm again from its shortcut" messages remain in `serve.go:471` and `provision.go:454,474`. They are not update refusals.
  - Covered: no doc quotes the old update wording.
- **`swap` and `runFarm` signatures, `farmTierRun` machine parameter, `placement.farmMachine`:**
  - Covered: the only callers are `await`, `run.go:747`, `farmroute.go:135` and `farmattempt_test`.
- **`FarmConfig.TierParallel` type:**
  - Covered: `farmattempt.go`, `farm_test.go:184`, `config_test.go` rows and `ConfigSpec` `OpenMapShapes`.
  - No impact: `configreg_test.go:291` lists the key name, which did not change. `hubgeom/webstergeom_test.go:152` reads `gate.tier_parallel`, a different key.
- **The `gate.farm.tier_parallel` key shape:**
  - Covered: `template.yaml`, the `gateslot` and `gatecli` doc.go files, `keynames.go`, `docs/gate-farm.md` and `docs/overview.md`.
  - Not covered: PATTERN-config-layers' reinterpretation rule (finding 1).
  - Not covered: the old-shape refusal message (finding 3).
- **Commit trailers:**
  - Covered: a9680ef carries `Root-Cause:` for both bug fixes. e98e1c5 is no bug fix, so it needs none.
  - Not covered: no commit carries a `Pattern-Departure:` trailer for the skipped reinterpretation (finding 1).

**Findings:**

1. **BLOCKING · design** · `internal/gateslot/config.go:473` (`decodeFarmTierParallel`)
   - **Summary:** the diff changes what an existing `gate.farm.tier_parallel` value means, from tier→count to farm→tier→count. It ships no `configreg.Reinterpretation` and no `Pattern-Departure:` trailer.
   - **Effect:** a hub file in the old shape now fails the strict load, and every gate run fails with it.
   - **Evidence:** `pattern/PATTERN-config-layers.md:177` says "Changing a hub config value's meaning: a binary carries a `configreg.Reinterpretation`…". The only justification is the claim at `_lym/landing/summary.md:48-50` that no hub file sets the key. No trailer appears in `git log` over the range.

2. **LOW · consistency** · `internal/lymdirs/dirs.go:229-230`
   - **Summary:** the `FarmUpdateRecordName` doc still says the record keeps "the build it last refused, with the cause". The record now keeps each refused build within a bound.
   - **Evidence:** `dirs.go:230`, against `update.go:65-66`.

3. **LOW · design** · `internal/gateslot/config.go:480-481`
   - **Summary:** the old-shape refusal builds its example from the refused entry's own key. An entry `tier1: 8` is told "such as gate.farm.tier_parallel.tier1.tier1", which presents the tier name as the farm machine name. The way forward should name a `&lt;farm machine&gt;` placeholder, as the docs and template do.
   - **Evidence:** `config.go:480-481`. The test `config_test.go:381` pins this wording.

Tool calls:
- A grep across the repo for the changed key, record file name and old message, because my context lacked readers outside the diff.
- A read of the `lymdirs` record doc, the `gatecli/farm.go` status `refused` key, the update section of `docs/gate-farm.md` and the update section of `farmserve/doc.go`, because the grep pointed at them.

I created no throwaway repositories.
