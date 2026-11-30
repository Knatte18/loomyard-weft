```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, read-only. I traced the paths statically and ran no tests.

**Cases run** (`fe` = `internal/fabricengine`, `fc` = `internal/fabriccore`)

| Function or branch | Case run | Result |
|---|---|---|
| `runRule` with the new flows | action-first flow (hub pull) with an empty `latest` phase; failed action ending its list; facts set after actions | correct |
| `PullRule`, `PullVerdict`, `runPull`: opening | unsupplied seam; `SkipGit`; merge record; merge-record read error | correct |
| Pull, records side | namespace error; probe error; no upstream; standing and upstream anchor stops (`weftStop` always wraps `ErrAnchorChange`, so skipping the code side matches); branch read error | correct |
| Pull, failed fast-forward | sides read error; nothing behind; behind with no or some dirty paths; ended-set read errors | correct, except finding 2 |
| Pull, replay outcomes | done; conflict; dirty; refusal; dirty-paths read error | finding 1 |
| Pull, code side | fetch, resolve, owed, dirty and fast-forward failures; level head; rewound prime and task branch; unreached commit; rebuild or index failure; empty index; no anchor; failed reset or reanchor | stages and refusals correct |
| `BoltPullRule`, `runPull`, lock | namespace error; failed fetch with no upstream, an upstream or a read error; sides error; failed fast-forward; each replay class; lock released on error; write lock handed back | correct (the second namespace read is cached) |
| `HubPullRule`, `HubPullVerdict`, runners | failed board pull; `SkipGit`; beam list error; unreadable beam; probe error; no upstream; warning appended | correct |
| `ReplayRule`, `ClassifyReplay`, `ReplayVerdict`, `runReplay` | nothing ahead; unsupplied codec; handed-over only; failed Finalize read; failed tag or pick; failed baseline or end read; failed apply, tag or commit; refused restore; every replayer empty; ledger finding with no entry; mutation records | correct for every field a caller reads |
| `EndedSetNext`, `readEndedStep`, `readEndedSet` | no slugs; empty history; slug found mid-history; read error | correct |
| Finalize rules, `pairFinalizeRows`, `primeFinalizeRows` | pair gone; pair status missing or undecodable; parent holds or lacks the work | correct |
| `withoutFinalizeEntered`, `readOriginEnded` | empty set; handed-over only; unsupplied seam | correct |
| `pushClassified` refusal pass-through | retry returns a `*Refusal` | no failed-push record, refusal returned; finding 3 |
| Seam coverage of the new `installedRunRecordPaths.Load()` sites | records push paths and retries | each retrying path refuses first |
| `FastForwardRule`, `runFastForward` | record present; read errors; dirty; not a fast-forward; `SkipGit`; failed reset | correct |
| `ParentTipsRule`, `runParentTips` | fetch error; no upstream; equal; each ancestry error | correct, same error wording |
| `CodeTipSettleRule`, `ReturnToPreviousTransition` | no upstream; one transition; no code tip; no status; parse or write error; nothing committed | correct |
| `UpstreamRunUnfinished`, `fabriccli` codec adapters | no record; undecodable bytes; run-lock adapter | correct |
| Reconcile rule, readers, runners | empty list; gone pair; unreadable layout or branch; missing repo; failed resolve or adopt; raw or unmanaged; lock-dir failure; move record; marker errors; push failure; wire failure; one refused removal; vanished pair; binding with no origin or record | correct results |
| `HeadAnswerKept`, the four path-taking reads, `StencilSource`, `StencilBaseByStamp` | path absent at a revision; read errors | correct |

**Findings**

1. **LOW, design**, `internal/fabricengine/pull.go` (`pullSteps.replay`, `readWeftDirty`) with `internal/fabriccore/pull.go` (`pullRecordsNext`, the `OutcomeReplayDirty` branch).
   - After a dirty replay, the dirty paths are now read after the push lock and the weft write lock are released. The runner's `defer release()` fires when the action returns, and `FieldWeftDirty` is asked afterwards.
   - At the base, `settleUnmovedWeft` called `weftDirtyPaths()` while its deferred `release()` was still pending, so the read ran under both locks (see the removed code in the `pull.go` diff).
   - A concurrent weft commit in that gap can leave the stop naming no paths, or other paths than the ones that refused the replay.

2. **NIT, design**, `internal/fabricengine/pull.go` (`runPull`, the `outcome.WeftWarned` Warn).
   - `weft pull failed, continuing to warp` is now logged after the whole flow, including the code fetch, reset and re-anchor.
   - The base logged it before the code side started, so the log order no longer shows that the records failure came first.
   - A process killed during the code side now logs nothing about the records failure.

3. **NIT, design**, `internal/fabricengine/pushclassified.go:159-175`, with `sleep` at 227-231.
   - After a retry returns a `*Refusal`, the push rule still runs its remaining rounds. Only `BackoffSleep` is replaced by a no-op.
   - `pushJob.sleep` therefore still logs `rejected push retried` with an attempt number for each round in which no retry runs.

**Tool calls**
1. `anchorstop.go`, `pull.go` stop builders and lock helpers, `originNamespaceAt`, `runLocks`: the manifest lacked these bodies, which decide the anchor-stop, dirty-stop and namespace-read cases.
2. Grep for `refuseUnsuppliedSeams`, `pushClassified`, `retryWeftPush` and `PushWeft`: needed to check that every records push path reaching the new seam loads refuses first.
