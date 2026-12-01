```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's bounds, guarantees and claims about existing code with concrete counterexamples.

**Findings**

1. **BLOCKING, D2 (fetch bound).**
   - **Claim broken:** D2 says "A fetch runs at most once per side per run. A second fetch of a side runs only when the rule names that side's tracking ref in `Reread` after a rejected push." Two existing loops refetch for other reasons.
   - **First counterexample, origin judge:** `internal/fabriccore/originjudge.go:101` answers `waitFor(facts.RetryInterval)` with `Reread: FieldOriginRefs`, and the engine's origin-refs read fetches (`internal/fabricengine/originjudge.go:115` sets `facts.Fetched = true`). So a reconcile against origin whose first read failed in transit fetches again after the wait, and no push was rejected.
   - **Second counterexample, remote teardown:** `internal/fabricengine/remoteteardown.go:272`, `:304` and `:323` fetch one tip at a time, by SHA and by `refs/heads/<branch>`, once per branch. A remove that tears down a pair with several branches fetches the same side several times.
   - **Third counterexample, push:** `pushclassified.go:349` (board) and `:408` fetch within one push job.
   - **Result:** read literally, D2 breaks the origin judge's backoff loop and the teardown child. Otherwise it is not the bound it claims to be.
   - **Fix:** state the bound in terms of the core: a fetch runs once per side per phase, and again only for a field an answer's `Reread` names, whatever the cause. Name fetch-by-SHA of a single tip as a separate typed read that D2's bound does not cover.

2. **MEDIUM, D2 (read once per run) and PATTERN-fabric-core's lock rule.**
   - **Claim at risk:** "A run reads a field at most once and keeps its value for the run," with phases "early refusals before any lock, the rest under the verb's lock."
   - **Counterexample:** a field read in the pre-lock phase for an early refusal, such as a branch tip, worktree entry or dirtiness, then held for the run. A concurrent verb of another process changes it before this run takes the lock. Under D2 the rule decides under the lock on the pre-lock value, which is a TOCTOU the lock exists to prevent.
   - **Today's behaviour:** `runRule` (`executor.go:143-158`) locks on the phase answer, and the per-verb `read` closure decides what to read in that phase. For example, `pushJob.read` (`pushclassified.go:258-268`) reads `FieldPushSide` differently per phase and on second reads (`HasUnpushed` again). A field's read already depends on the phase and on whether it was read before. "Once per run" would flatten that.
   - **Fix:** key the memo on field and phase, or require every field asked under a lock to be read under that lock.

3. **MEDIUM, D1 (pull at most 8 top-level processes).**
   - **Problem:** the record's own count is one fetch and one ahead/behind count per side, one status per side and one warp fast-forward. That is 7, before the weft fast-forward.
   - **Fetch cost:** `gitrepo.Repo.Fetch` (`internal/gitrepo/pull.go:60-71`) reads the refspecs through go-git, so it spawns nothing extra. But `pull.go`'s weft path also runs `PullWeft`, which fast-forwards the weft and is another spawn.
   - **Other spawns:** the spawn report lists further per-call production spawns that pull and push reach: `remote get-url --push origin` (966), `rev-parse --git-path hooks` (567), and `config` writes of `maintenance.auto`.
   - **Result:** 8 holds only if none of these sits on pull's path. The record states the figure without that check, and it rests on the explorer's estimate of 10 to 18.
   - **Fix:** list pull's processes one by one in the record, or say the target of 8 is provisional until the before measure.

4. **MEDIUM, D4 (no engine file calls `gitexec`) against D5 and the executor.**
   - **Conflict:** `outcomeClassOf` maps errors to classes through `gitexec.IsTransportFailure` (`executor.go:231`), and 29 production sites inspect `gitexec.GitError` or transport failure. D5's seed-push move also keeps "the push's error class" as an engine-read fact, which needs `GitError` inspection.
   - **Result:** "No engine file calls `gitexec` directly" is either violated by the one place PATTERN-fabric-core says maps errors to classes, or forces that mapping into `gitrepo`. The record does not say which.
   - **Fix:** narrow D4 to "runs no git through `gitexec`; error classification through `gitexec`'s error predicates stays in the engine's outcome mapping."

5. **MEDIUM, D1 and D7 (the broad tests run unchanged on the merge base).**
   - **Problem:** D7's tests assert "each refusal's class" and the mutation record entries. D3 merges action kinds, and D5 adds core rows and makes refusal wording core data. If the tests name any core class or constant that D3 or D5 introduce or rename, they do not compile at the merge base. D9 holds only the exported engine API, not `fabriccore`'s types.
   - **Result:** the harness claim holds only if the tests assert through engine-exported errors and `fabriclayout` mutation kinds that exist at the merge base.
   - **Fix:** state that restriction in D7.

6. **LOW, D4 (`gitrepo.New` "only in the reader and the runner registry, so one run opens each side's repository once").**
   - **Problem:** two call sites in two components open each side twice unless they share the handle. Detached children, such as the teardown child and `SpawnPairPush`, open their own in another process.
   - **Result:** "once" holds only per component and per process.
   - **Fix:** say the reader and registry share one handle per side per run.

7. **LOW, D8 and D9 (error types and sentinels stay; wording may change).**
   - **Problem:** the record checks only callers that use `errors.Is` and `errors.As`. A caller outside fabric that matches message text, such as a CLI or test that asserts `err.Error()` contains a phrase, breaks under D8. D9's criterion then admits that breakage as "forced by D8's wording change" instead of catching it.
   - **Bound:** the record does not say who may depend on wording, such as refusal text an agent reads as its way forward. PATTERN-refusal-way-forward covers webster, shed and loom refusals that may embed a fabric refusal's way forward.

**Claims attacked**

- D2, fetch once per side unless a push is rejected: broken (finding 1).
- D2, field read once per run together with pre-lock phases: broken in principle, TOCTOU (finding 2).
- D2, ahead and behind is one `rev-list` per pair: held. The writer pinned it on git 2.53.0.
- D2, status stays one spawn per side and phase: held.
- D2, detached children read their own snapshot: held, matching PATTERN-fabric-core.
- D1, pull at most 8: unverified and at risk (finding 3).
- D1, line target reachable: an estimate, already named under Open risks. Not broken.
- D1 and D7, the broad tests run on both sides: at risk (finding 5).
- D3, the destruction gate and mutation record kind for kind: held as stated.
- D4, no `gitexec` in the engine: conflicts with error classification (finding 4).
- D4, one `gitrepo.New` per side: weak (finding 6).
- D4, the remote-refs lock stays through `gitrepo`: held, since `FetchWithArgs` lives in `remoterefslock.go`.
- D8 and D9, the compatibility bound: partly held (finding 7).
- D9, about 270 importing test files: taken from the explorer's figure and not re-checked. No counterexample.

**Tool calls**

1. Grepped `executor.go` for phases, locks and `gitexec` use, and counted `gitexec` error inspection in the engine. My context lacked `runRule`'s lock and error-mapping lines.
2. Grepped `fabriccore` for wait, backoff and `Reread`. My context lacked which loops reread after a wait.
3. Grepped `gitrepo` for the `Fetch` and `PullWeft` spawn shape. My context lacked whether `Fetch` spawns for its refspecs.
4. Grepped the engine for the `FieldPushSide`, `FieldOriginRefs` and `FieldRemoteWarp` readers and listed the engine files that fetch. My context lacked which rereads fetch.
5. Read `pushclassified.go` around `pushJob.read` and grepped `Fetch` in the push, origin judge and remote teardown files. My context lacked the push reread's behaviour and the teardown's fetch-by-SHA sites.
