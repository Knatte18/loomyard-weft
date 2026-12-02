```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone. The record holds no `Added after Discussion` entries.
- G1. Update refusals name a working way forward (bug)
- G2. The update record keeps each refused build, bounded (bug)
- G3. Per-tier parallelism keyed to the farm, with Discussion choosing between the farm's Hello and a hub map with the farm machine as a level

**Changes and the decision each traces to.**
- C1. Three refusals for a cause on the farm machine now carry a retry clause and a deferred `closeAt`. They are in `begin` (CreateTemp fails) and in `swap` (keeping the own binary fails, putting the new one in place fails). This brings in `updateRetryAfter`, `retryClause`, the new `retryAt` return of `swap` and the close in `await`. Traces to G1.
- C2. `updateRecord.Refused` becomes a bounded `[]refusedBuild` with `refusal` and `refuse`, and `maxRefusedBuilds` sets the bound. `updateRefusal`, `swap` and `restorePrevious` use the new methods. Traces to G2.
- C3. The `internal/farmserve/doc.go` paragraph is rewritten to describe C1 and C2. Forced by C1 and C2.
- C4. `update_test.go` changes:
  - a new row in `TestUpdateRefusal`;
  - `TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound`;
  - `TestACallerRefusedWithinTheBoundIsClosedWhenItEnds` is reworked into a table that adds the "cannot receive" row;
  - the record-shape edits in two other tests.
  The rows trace to G1 and G2; the shape edits are forced by C2.
- C5. `FarmConfig.TierParallel` becomes `map[string]map[string]int`, decoded per farm machine. This covers `decodeFarmTierParallel`, the `OpenMapShapes` entry and the refusal of the old tier-only shape. Traces to G3, which the record's own option 2 allows.
- C6. `placement.farmMachine` is filled from `view.machine` and passed through `runGreenAware`, `runFarm` and `farmTierRun`. Traces to G3: "the tier run reads the entry of the farm it holds".
- C7. Docs, comments and the template are updated for the new key shape: `docs/gate-farm.md`, `docs/overview.md`, `internal/gatecli/doc.go`, `internal/gateslot/doc.go`, `keynames.go` and `template.yaml`. Forced by C5.
- C8. Tests follow the new key shape:
  - `farmattempt_test.go`: the rows are re-keyed and an "another farm" row is added;
  - `config_test.go`: rows are added for two farms and for refusing the old shape;
  - `farm_test.go`: the template literal changes.
  These trace to G3, and the literal edits are forced by C5.

**Decisions and the changes that build them.**
- G1: C1, C3, C4. Every update refusal that told the caller to start the farm from its shortcut has been rewritten. The `shortcut` wording that remains in `internal/farmserve/serve.go:471`, `provision.go:454`, `provision.go:474` and `scheduler.go:328` belongs to start, provision and root refusals, not update refusals. The update refusals the diff leaves alone already name a way forward that resends the update:
  - receive give-up (`internal/farmserve/update.go:279-281`) closes the connection;
  - pending/blocked (`internal/farmserve/update.go:229-231`, 361-363) closes the blocked connection;
  - the swap bound (`internal/farmserve/update.go:146-148`) closes the connection when the bound lifts;
  - the drain refusal (`internal/farmserve/scheduler.go:78-80`);
  - refused-for-good probe refusals point to a build change.
- G2: C2, C3, C4.
- G3: C5, C6, C7, C8. The choice between the two options is made in the diff and explained in the commit message of e98e1c534. That is enough, since the entry leaves the choice open.

**Findings.** None. Every change traces to a goal point or is forced by one that does, and every goal point is built.

Tool calls:
1. `internal/farmserve/serve.go:455-480`, to check whether the remaining "shortcut" refusal is an update refusal (my context had only its grep line), plus a grep of the record for `Added after Discussion` entries.
2. The `drainRefusal` wording in `internal/farmserve/scheduler.go`, to check that this update refusal names a working way forward (my context had only its name).

No throwaway repositories were created.
