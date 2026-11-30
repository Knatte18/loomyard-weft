```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points and `Added after Discussion` entries, and checked whether every goal point is built.

**Per change → what it traces to**

| Change (hunks) | Traces to |
|---|---|
| `jacquard-recipe.yaml` adds the Ahead-Check row with `Record-Seed on_done: Ahead-Check` and the header row lists; `shedrecipe/registry.go` `"AheadCheck"`; `entries_aheadcheck.go` `aheadCheckEntry` | Goal "Takes" D2: the row between Record-Seed and Drift-Baseline, registered in the one shedrecipe map |
| `loomshed/aheadcheck.go` `startOver`/`removeRecord` | Goal D2: the entry step removes a record holding a verdict, clears `ahead_of`, and keeps a first-yield-only record |
| `aheadcheck.go` `Call`, path with no unlanded dependency | Goal D2: no record when every dependency has landed |
| `aheadcheck.go` `takeSnapshots`/`writeSnapshot`; `loomcli/aheadwiring.go` `aheadSnapshot`; `fabricengine/recordsreads.go` `PairRecordsSnapshot`/`pairRecordsTip`/`ErrRecordsTipUnreadable` (and its file header); `loomengine/planaheadpaths.go` | Goal D2: snapshot into `_lym/loom/ahead/&lt;slug&gt;/` through fabric, local tip vs origin's |
| `takeSnapshots` Stuck branch with the `lym fabric pull` / `lym loom resume` way forward | Goal D2: Stuck on an unreadable tip |
| `aheadcheck.go` `awaitApproval` | Goal D2: yield on an unapproved snapshot plan with the first-yield time; the wait verdict past `snapshot_wait_min` with reason `snapshot plan not approved` |
| `Call`, not-planned branch; `loomcli` `aheadDependencies`/`countsAsPlanned`; `loomrecipe/names.go` `PastPlanApproval` | Goal D2: the wait verdict with no session for a dependency that no longer counts as planned. `PastPlanApproval` is the "counts as planned" test this point needs; that it sits outside the record's Scope list does not matter, since that list is not the measuring stick |
| `contracts/stencils/loom/loom-template-ahead-check.md`, registration in `stencils.go`, `markers_test.go`; `AheadCheckTable`; `aheadCheckModel` | Goal D2: the check session from the new stencil at `tapestry.plan_ahead.check_model` |
| `aheadcheck.go` `writeVerdict`; `aheadCheckDeps.SetAheadOf` | Goal D2: writing B's `ahead_of` with the verdict |
| `PlanAheadRecord`/`ReadPlanAhead`/`UpdatePlanAhead` (park, merged tip, realigned, merged and settled fields included) | Goal Delivers: the record at `_lym/loom/plan-ahead.json` with its one parser and full shape |
| `ParseAheadVerdict`/`NewAheadVerdictGate` | Forced by the check session (its verdict file needs a parser and a gate) |
| `tapestry.yaml` `plan_ahead` area; `tapestry.go` `PlanAheadConfig` and load checks; `keys.go` `areaPlanAhead`/`FullKeyName`; `aheadSnapshotWait` | Goal Delivers: the two settings, their defaults, the refusal below 1, and keys named through `configengine.KeyName` |
| `boardengine/task.go` `AheadOf`, `clearEndedRunFacts` | Goal D9: the field; cleared on cancel, discard and landing through any non-run status |
| `board.go` `SetAheadOf` + `writePushed`, with `SetStatusPushed` folded onto it | Goal D9: own setter, committed and pushed like a status transition, never through `SetRunStatus`. The refactor is forced by sharing that push path |
| `store.go` `SetAheadOf`, `SetStatus` clear, `UpsertPayloadKeys` doc; `sketch.go` `withoutRunFields` | Goal D9: only its own setter writes it, it is a run fact, and it is cleared with the run status |
| `replay.go` `replayFields` `ahead_of` | Goal D9: joins `replayFields` |
| `runlock.go` `cloneTasks` and the `scopeChanged` doc; `rename.go`; `store.go` `removeEntry`/`Prune` | Goal D9: every other writer carries the field, and it is no scope change. Stripping removed or pruned slugs mirrors `depends_on`, and an absent slug counts as landed, so this is the carry the goal asks for, not new scope |
| `render.go` `aheadText`/`atCell`/`metaLine`, `AheadAwaitRow`/`DependencyAwaitRow` | Goal D9 render, and Goal Exports: the two row names as the render reads them |
| `boardengine/doc.go` | Forced by the D9 changes |
| `interruptpolicy.go`, `loomshed.go` `NameAheadCheck`, `loomshed/doc.go`, `shedrecipe/doc.go`, `recipe.go` `Env.AheadCheck`, `loomcli/wiring.go` | Forced by the new row (Exports: the row name) |
| `reportengine/timingspans.go` | Forced by the new row (timing phases) |
| `shuttleparity/seats.go` | Forced by the new seat table (PATTERN-engine-parity) |
| `envkit`, seam annotations, `intentionallyNil` rows, `shedbuild` engine config, `battencli` stage numbers, `loomrecipe` block/progress/entry-number/shape/sequence tests | Forced by the new row and seams |
| `docs/overview.md`, `pattern/PATTERN-sole-parsers.md` | Forced doc and rule-document updates (the new on-disk formats and their sole parser) |
| Tier0 and tier1 tests in `loomshed`, `shedrecipe`, `loomengine`, `loomrecipe`, `boardengine`, `fabricengine`, `loomcli` | Goal Delivers: the row's tier0 and tier1 tests |

**Per goal point → changes that build it**

- **D2, row placed and registered:** the recipe row, the registry entry and `aheadCheckEntry`.
- **D2, entry step:** `startOver` and `removeRecord`.
- **D2, no record when every dependency landed:** the landed-only branch of `Call`.
- **D2, snapshot local or origin:** `PairRecordsSnapshot`, `aheadSnapshot`, `takeSnapshots` and the snapshot paths.
- **D2, Stuck on an unreadable tip:** the Stuck branch of `takeSnapshots`.
- **D2, yield and first-yield time:** `awaitApproval`.
- **D2, wait past `snapshot_wait_min`:** `awaitApproval`.
- **D2, wait with no session:** the not-planned branch of `Call`, `countsAsPlanned` and `PastPlanApproval`.
- **D2, check session at `check_model`:** the stencil, `AheadCheckTable` and `aheadCheckModel`.
- **D2, write `ahead_of` with the verdict:** `writeVerdict` and the `SetAheadOf` wiring.
- **Left to `ahead-await-merge`:** the goto refusal after a code commit, the park at Ahead-Await and the re-call past `respawnCap`. None of these is built, as the goal asks.
- **D9, every bullet:**
  - The field: `task.go`.
  - The setter, pushed and never through `SetRunStatus`: `SetAheadOf` and `writePushed`.
  - Set by Ahead-Check and cleared at its entry: `writeVerdict` and `startOver`. The D3/D5 clear steps come in later parts.
  - Cleared on cancel, discard and landing: `clearEndedRunFacts` in `Store.SetStatus` and `normalizeTask`.
  - Replay: `replayFields`.
  - Every other writer carries it: `cloneTasks`, rename, remove/prune, sketch, and the upsert refusal.
  - Render: `aheadText`, `atCell` and `metaLine`.
  - No scope change: the `scopeChanged` doc and no comparison added.
- **Delivers:**
  - Record, path and parser: built.
  - Settings, defaults and key-name messages: built.
  - Board field, setter, carry, clear and render: built.
  - Tier0 and tier1 tests: present.
- **Exports:** record type, path, parser, snapshot layout, `NameAheadCheck`, the two settings, `Task.AheadOf` with `SetAheadOf`, and `AheadAwaitRow`/`DependencyAwaitRow`. All built.
- **Added after Discussion (parent, 2026-11-29), "Not for now" cuts nothing:** asks for no code. Nothing is built on the deleted risk bullet; the summary says so.
- **Added after Discussion (arbiter, 2026-11-29), "Not for now" cuts nothing:** asks for no code. Same as above.
- **Added after Discussion (arbiter, 2026-11-29), round-3 acceptance:** neither requirement belongs to this part. The respawn-cap re-call is left to `ahead-await-merge` by the goal. The way forward for D5 step 8's Stuck on gate findings belongs to D5, which is not part of this task's Takes. No change is expected here, and none was made.

**Findings**

None. Every change traces to a goal point or is forced by a traced change, and every goal point this part takes is built by at least one change. No `Pattern-Departure:` trailer is present, and none is needed.

Tool calls: none. The context already held the diff, the decision record, the board entry and the commit log.
