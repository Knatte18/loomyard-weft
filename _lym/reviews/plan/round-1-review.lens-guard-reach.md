```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: I checked whether each guard, refusal or branch the cards add can be reached from a real entry point, and whether the site it guards recurs on a path no card guards.

**Per guard: reachable or not**
- Card 1, usage read at every terminal outcome: reachable. Died, timeout and api-error finalizes exist (`wait.go:1884`, `finalize`).
- Card 2, missing rollout or a rollout with no total returning the zero value: reachable.
- Card 3, hook at finalize, and the never-started run (no session id) not reported: reachable.
- Card 3, hook in `stopRecorded`: reachable. Sampler-Session stops through `StopStrand` (`internal/loomshed/samplersession.go:227,247`).
- Card 3, stop of a record that is already terminal not reported again: reachable.
- Card 4, `RecordSessionUsage` locate/read failure, no `TranscriptReader`, and failed write: reachable.
- Card 5, absent status file giving an empty row: reachable.
- Card 6, failed board or profile read at Seed: reachable.
- Card 6, Finalize resumed past the merge with no held parent head: reachable.
- Card 7, `cost_min_runs` under 1 refused: reachable from a hub value.
- Card 9, invalid `raddle` model-spec refused: reachable.
- Card 12 `Parse`, unknown key or malformed file: reachable.
- Card 12 `Check` and `RecheckBoard`, each finding: reachable from the agent's proposal or a moving board.
- Card 13, `validateLabels` refusing `sketch` on a non-raddle task or a project: reachable. `validateWrite` ends in `validateLabels(incoming)` (`store.go:427`), so a plain promote of a labelled Sketch meets it first, as the card says.
- Card 13, `checkDiscussedPromotion`: reachable on the board write path through a plain promote of a discussed note stripped of its label, or `--recipe darn`. It is not reachable on the Bolt replay path (finding 3).
- Card 14, store slug refusal on upsert, rename and `promote --recipe raddle` of a filed part made a note again: reachable.
- Card 14, store read error refusing a slug-making write: reachable.
- Card 14, exemption of the made entry whose `created` matches the store's own Sketch record: **not reachable** (finding 2).
- Card 15, replay setting store files aside on a refused or lost add: reachable.
- Card 16, `FileRaddle` `Check` refusal wrapped in `ErrRaddleRecheck`: reachable through a concurrent board write.
- Card 16, `FileRaddle` done marker (store dir with matching `created` and hash): reachable. The re-file it guards against recurs unguarded (finding 1).
- Card 16, `ReleaseTasks` and `EndRaddleEntry` no-write branches: reachable.
- Card 19, gate fail, `onPass` error and unparsable proposal: reachable.
- Card 20, no `RaddleWrite` row (darn worktree) and current row elsewhere (raddle run at Raddle-File): reachable.
- Card 20, `raddle-approve` with no passing propose this session, invalid proposal, moved board: reachable. A return, or any new call of the row, raises `session`.
- Card 21, `AutoApprove` read error: reachable.
- Card 21, fresh-entry clearing on a return or goto: reachable.
- Card 22, D6 failure at filing, hash mismatch, recheck failure, `ErrRaddleRecheck` return, halt at max returns, step 4–7 failure halts: reachable.
- Card 22, step 3 skip by `StoreDone`: reachable.
- Card 24, raddle task with no stored record: reachable through a hand upsert with recipe `raddle`, released.
- Card 24, store holding the slug as another Sketch's, or as a filed slug: reachable through card 14's replay bound.
- Card 24, own Sketch slug with own `created` passing: reachable, but only after a cancel, and it leads into finding 1.
- Card 25, `HandOff` and marker-write halts, marker-present skip: reachable.

**Findings**

1. **MEDIUM — design — card 16 `FileRaddle` / card 22 step 3 / card 24 `raddleStartRefusal`.** The store's step-3 marker matches on `created` and hash. A Raddle-File reached after step 3 with a different approved proposal therefore files a second set of entries and overwrites the store directory. That drops the first filing's slugs from the store, and with them the no-reuse rule over those slugs.
   - **Reaching path A:** a halt after step 3 (for example a failed `CreateBeam`), then `lym loom goto Raddle-Write`. Card 21 takes a goto as a fresh entry. The operator approves a changed proposal, so `StoreDone(created, newHash)` is false.
   - **Reaching path B:** card 24 deliberately passes an entry whose slug the store holds with its own `created`, "so a resumed raddle run past its filing starts". `refuse` judges only a start with no status file, so that pass serves only a fresh start after `lym batten cancel`. The entry stays open until step 7, so it can be released and re-run. The new run's Raddle-File then sees a new hash and re-files.
   - **Evidence:** `_lym/plan/16-board-raddle-writes.md:31`; `22-raddle-file-producer.md:25,28`; `21-raddle-write-producer.md:45`; `24-batten-raddle-start-guard.md:26`; `internal/battencli/startguard.go:195` (no-status-file branch).
   - **Fix:** treat a store directory whose `created` is the run entry's as step 3 done whatever its hash. `FileRaddle` refuses a different hash for the same `created`, naming the earlier filing. Card 24 refuses, rather than passes, a fresh start whose own Sketch record is already in the store.

2. **LOW — design — card 14 `checkNewSlugs` exemption.** The exemption for a made entry whose slug and `created` match the store's own Sketch record guards a state that cannot occur. The store holds a Sketch slug only after D9 step 3's write. By then the run's entry is already a task, and the run lock holds it. `checkNewSlugs` judges only made slugs: an add, a note made a task or project, or a rename (`internal/boardengine/slugrule.go:30`). No real write makes that slug again with the same `created`.
   - **Evidence:** `_lym/plan/14-raddle-store-slug-rule.md:25,31`; `slugrule.go:30`.
   - **Fix:** state in the Intent that it is a decision-licensed fail-safe with no reaching path, or drop the row that tests it.

3. **LOW — design — card 13 `checkDiscussedPromotion`.** The rule runs only in `boardCriticalSection`. The Bolt replayer applies another machine's entry changes through `validateWrite` alone, a fact card 14's own Bound states. So a plain promotion of a discussed note made on a machine that had not pulled this binary lands on origin unjudged. Card 13 states no bound for that path.
   - **Evidence:** `_lym/plan/13-board-promote-raddle.md:34`; `14-raddle-store-slug-rule.md:29`; `internal/boardengine/store.go:342-427`.
   - **Fix:** add a Bound sentence naming the replay path and what still meets such an entry. Card 24's start guard covers it only when the recipe is `raddle`.

**Tool calls**
1. grep for `validateWrite`'s `validateLabels` call, Sampler-Session's stop path and the upsert field list. My context lacked the label-check call site, how Sampler-Session stops, and whether an upsert can change kind.
2. Read of `store.go:342-381` (`validateWrite`). It was not in my context.
3. grep of `store.go:381-430` and the `validateLabels` callers, to confirm `validateWrite` ends in `validateLabels`.

I created no throwaway repositories.
