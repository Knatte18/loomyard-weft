## Goal

Engine broad tests, part 2: the remaining flows, the destruction gate table, per-call trace2 directories and the cut to 60 tests

Takes: fabric-tests-locks' rig and assertion helpers; D1's table rows for the test count, the builder calls and the per-call trace2 counting run
Delivers: D7's remaining flow tests: reconcile local and against origin, clone fresh and adopting, pull fast-forward and rewrite, push success and the rejection classes, commit of records scoped, merge landing and handover, takeover; the destruction gate's four checks as one table-driven test through the exported verbs that destroy; D1's per-verb-call `GIT_TRACE2_EVENT` directory, set for that call alone when a counting run asks for it and off otherwise; the deletion of every other engine test but `TestEngineTests_StayWithinTheBuilderCallCap` and `TestBuilderCalls`, with `builderCallCap` set to the measured total. This part's landing commit is D1's before side
Exports: the counting-run switch the broad tests read, documented in the rig, which fabric-redesign-measure runs on both sides

## Scope

The part changes these packages:

- internal/fabricengine (about 1500 changed lines)

## Decisions

### D1 — Targets, and the report that measures them

Decision: The change meets these targets and states each before and after figure in `docs/research/speed/fabric-engine-redesign-2026-12.md` (new), with the commit each side was measured at.

| Figure | How it is measured | Before | Target |
|---|---|---|---|
| Fabric production lines | all lines of non-test `.go` files in `internal/fabricengine`, `internal/fabriccore`, `internal/fabriclayout` and `internal/fabriccli`, plus the net growth of `internal/gitrepo`, `internal/dotgit` and `internal/gitexec` from the merge base | 54,685 at `0e4f21e36` | about 44,000 |
| Engine production lines | the same count for `internal/fabricengine` alone | 34,584 at `0e4f21e36` | about 22,000 |
| Engine top-level tests | `func Test` count in `internal/fabricengine`'s test files | 466 at `0e4f21e36` | at most 60 |
| Engine builder calls | the total `TestEngineTests_StayWithinTheBuilderCallCap` counts | 2,001 at `0e4f21e36` | at most 400, with the cap set to the measured total |
| Engine `tier1` time | median of three `lym gate test --wait --tier 1 ./internal/fabricengine` package times, both sides in one session | 155.3 s in `docs/research/speed/fabric-core-remeasure-2026-12-01.md`, measured again for the before side | at most 40 s |
| Git processes per verb | top-level git processes each verb call starts, counted from `GIT_TRACE2_EVENT` files with processes carrying the `LYM_FIXTURE_GIT` marker left out, over D7's broad tests; each verb call writes to its own `GIT_TRACE2_EVENT` directory, set for that call alone in a counting run of D7's tests that runs one test at a time, separate from the timed `tier1` run, and the git processes of a detached child the call starts count toward that call | measured on the before side | no verb call above its before figure; the sum over all verb calls at least 40 percent lower; pull's fast-forward case at most 10 |

The before side of the time and git process figures is the commit that adds D7's broad tests, before any engine production change but the lock-wait test hook D7's lock tests need.
D7's tests drive only the exported API and that hook, both present there, so the same tests measure both sides.
A verb call's count is read once every detached child it started has exited,
which the counting run knows once every process started in the call's trace2 directory has written its exit event;
moving work into a child is then no cut.

Pull's fast-forward case starts at most these 10 processes:
on the records side a fetch, an ahead and behind count, a status, a fast-forward and the reanchor commit;
on the code side a fetch, an ahead and behind count, the owed-tips count, a status and a fast-forward.
Config and remote URL reads run in-process, and pull reads no hooks path.

Rationale: The entry asks for reachable targets in engine lines, git processes per verb and engine test time, set before the run.
Counting the net growth of the git client packages keeps a move out of fabric from counting as a cut,
which holds the operator's rule that a move shrinks its source by about what its target gains.
The line target follows from the engine's composition: comment lines, per-verb runners and readers, and the helpers they wrap make up most of the cut, as D2, D3 and D6 shape it.
The line targets are the operator's (2026-12-01, in chat to the orch): about 22,000 engine lines and about 44,000 fabric lines.
The support log measures a floor of about 18,260 engine lines and a central estimate of about 22,300 under D2 to D8;
the earlier 17,500 and 40,000 targets were unreachable without giving up decisions the record keeps,
and the operator chose to adjust the targets rather than the design.
The plan cuts further wherever it can without giving up what D2 to D8 keep; no per-file table of cuts is required.
The test time target rests on the fixtures, which in the remeasure started most of the engine run's git processes, so a cut to 60 tests removes most of the time.
A per-verb absolute process count other than pull's depends on the case a test fixes, so the binding per-verb target is relative to the same case on the before side.

### D7 — The engine keeps a few broad tests

Decision: `internal/fabricengine`'s tests are broad tier1 tests over real repositories built through `internal/hubforge`, one per action kind family and flow shape:

- add, with its rollback, and with `core.hooksPath` set in global config through `GIT_CONFIG_GLOBAL`, in a test that does not call `t.Parallel`,
  the post-checkout hook placed where that setting points;
- remove, with the archive tag and the remote teardown child;
- checkout and detach;
- cleanup and prune;
- reconcile, local and against origin;
- clone, fresh and adopting;
- pull, fast-forward and rewrite;
- push, success and the rejection classes;
- commit of records, scoped;
- merge, landing and handover;
- takeover;
- the destruction gate's four checks, as one table-driven test through the exported verbs that destroy;
- each lock's interleaving, one test per lock with an exported holder:
  the records write lock (`HoldRecordsWriteLock`), the pair push lock (`HoldPairPushLock`) and the remote-refs lock (`gitrepo`'s `HoldRemoteRefs`).
  Each test holds the lock through its holder, starts the verb, waits until the lock-wait test hook shows the verb blocked on the lock after its pre-lock phase,
  then writes the competing state and releases, so the order holds without timing.
  That hook, `AwaitLockWaitForTest`, fires today for the weft write lock and the board's push lock, never for the pair push lock or the remote-refs lock,
  so the card that adds D7's tests extends it to the pair push lock and to `internal/gitrepo`'s remote-refs lock.
  A lock with no exported holder, such as the hub workspace, origin, move and replay locks, gets no interleaving test, only the flow tests of the verbs that take it;
- a required seam left unsupplied.

Each drives only the exported API, with the lock-wait test hook as its one test seam, and asserts through engine-exported errors and `internal/fabriclayout` mutation kinds that exist on D1's before side.
Besides them, the engine keeps `TestEngineTests_StayWithinTheBuilderCallCap` and its counter's self-test `TestBuilderCalls`, as the cap's guard.
Every other engine test goes, narrow tier0 tests of helpers included;
a parser that moves into `internal/gitrepo` under D4 takes no test with it unless no gitrepo test reaches it.
`builderCallCap` in `internal/fabricengine/builderbudget_test.go` is set to the measured total after the cut.

Rationale: The operator's engine-test decision, and the entry's fourth idea point.
The destruction gate and the locks with an exported holder keep one test each because they are flow shapes no core row can stand in for, and an unchecked gate destroys data.
Asserting only names that exist on the before side lets the same tests measure both sides of D1.

## Constraints

- PATTERN-fabric-core: the core runs no git and does no I/O, and the engine takes the verb's locks, guards destructive actions, keeps the mutation record and alone maps an error to its class.
  D3, D4 and D5 keep all of it.
- PATTERN-fabric-boundary: only `internal/fabricengine` runs git on the code and records sides, destruction only in `internal/fabricengine/destroy.go`, and housekeeping only in `internal/fabricengine/housekeeping.go`.
  D4 keeps both files' git calls where they are.
- PATTERN-gitrepo-client-boundary: go-git reads go through `readGoGit`, and fetch and push take the remote-refs lock.
  D2's in-process reads use `internal/gitrepo`'s go-git reads; its config-key read is new.
- PATTERN-leaf-packages: `internal/dotgit` imports only the standard library, and `internal/fabriccore` only the standard library and `internal/fabriclayout`.
- PATTERN-test-speed: every test opens with `tiergate.Require`, and D7's tests are tier1 because they spawn git.
- PATTERN-code-conventions: a package's `doc.go` documents only that package, which D6 holds for the engine.
- `internal/dotgit` refuses a repository whose ref storage is not `files`, and its callers then ask git.
  Every in-process ref read of D2's reader, through `internal/dotgit` or go-git, keeps that fallback:
  a repository whose `extensions.refStorage` is not `files` is read through git.
- Each new `internal/gitrepo` read that runs git joins `gitrepoPinnedRunBoundMethods` in `cmd/lym/gitrepoboundary_test.go`.
- `TestEngineTests_StayWithinTheBuilderCallCap` holds the engine's builder calls at 2,001, its cap, at `0e4f21e36`.
  A card that adds D7's tests removes narrow tests in the same card, so the cap holds at every card.

## Auto-mode assumptions

- The line target counts `internal/fabriccli` with the other three packages, since it was part of fabric before the restructure.
- Every decision Q1 to Q8 of the support log's question ledger settles is a self-made pick: D1, D4, D7, D8, D9 and D10.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - push-rejection-classes-uncovered (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D7: `TestEngineTests_StayWithinTheBuilderCallCap` passes with the cap equal to the measured total; every remaining engine test is a broad tier1 test of a list item of D7, `TestEngineTests_StayWithinTheBuilderCallCap` or `TestBuilderCalls`.
- D1: the engine has at most 60 top-level tests, and its builder call total is at most 400.
