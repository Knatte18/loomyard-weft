## Goal

Engine broad tests, part 1: the shared rig, the lock interleaving tests, the unsupplied-seam test and the add, remove, checkout, detach, cleanup and prune flows

Takes: D7's list and its constraint that a card adding broad tests removes narrow tests in the same card, so `builderCallCap` (2,001) holds; the record's D7 rule, not PATTERN-fabric-core's current Tests section, decides which engine tests go, since the PATTERN rewrite lands in fabric-engine-comment-cut. `AwaitLockWaitForTest` (`internal/fabricengine/export_test.go`) already fires through `acquireHookedLock` for the weft write lock, the pull wait lock and the pair push lock at `pushclassified.go`, so the extension D7 names adds the remote-refs lock in `internal/gitrepo/remoterefslock.go` and any pair push path the hook misses.
Delivers: D7's steps: the lock-wait test hook extended to `gitrepo`'s remote-refs lock, the only engine production change before D1's before side; a shared tier1 rig over `internal/hubforge` with assertion helpers for refs, worktrees, tags, junctions, files and `internal/fabriclayout` mutation kinds; one interleaving test per lock with an exported holder (`HoldRecordsWriteLock`, `HoldPairPushLock`, `HoldRemoteRefs`), at least one over a verb whose rule asks a field before and under its lock; the unsupplied-seam test; the broad flow tests of add (rollback, and `core.hooksPath` through `GIT_CONFIG_GLOBAL` without `t.Parallel`), remove (archive tag, remote teardown child), checkout and detach, cleanup and prune; and the deletion of the narrow tests these supersede
Exports: the broad-test rig and assertion helpers in `internal/fabricengine`'s test files, and the remote-refs lock's lock-wait hook in `internal/gitrepo`

## Scope

The part changes these packages:

- internal/fabricengine (about 1420 changed lines)
- internal/gitrepo (about 80 changed lines)

## Decisions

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

## Acceptance criteria

- D7: one tier1 test per lock D7 names pins that the verb waits on the held lock and decides on the state written while it waited;
  one tier1 test pins that a verb whose run would use an unsupplied required seam refuses before acting, naming the seam.
