# Decision record — fabric-engine-redesign

## Goal

Redesign `internal/fabricengine` into a thin git adapter under `internal/fabriccore`'s rules.
Fabric's production code then shrinks below its size before the core restructure, 40,442 lines,
each verb spawns fewer git processes,
and the engine's tests shrink to a few broad tests over real repositories.
The operator's two decisions of 2026-12-01 on the entry bind the design; D7 and D8 carry them.

## Scope

In scope: the targets and their report (D1), one snapshot reader (D2), one shared runner per action kind (D3),
git only through the git client packages (D4), the remaining rules into the core (D5), the comment cut (D6),
the broad engine tests (D7), the git behaviour that may change (D8) and the PATTERN changes (D10).

Out of scope:

- changing the exported API that packages outside fabric call (D9);
- the tests of packages outside fabric, `internal/fabriccli` included, beyond what an engine change forces to compile or pass;
- one repository handle per run listing and the run reader's fabric reads, which `fabric-branch-and-handle` owns;
- the branches a pair's removal leaves behind and the landing commit reset off `main`, which `fabric-branch-and-handle` owns.

## Decisions

### D1 — Targets, and the report that measures them

Decision: The change meets these targets and states each before and after figure in `docs/research/speed/fabric-engine-redesign-2026-12.md` (new), with the commit each side was measured at.

| Figure | How it is measured | Before | Target |
|---|---|---|---|
| Fabric production lines | all lines of non-test `.go` files in `internal/fabricengine`, `internal/fabriccore`, `internal/fabriclayout` and `internal/fabriccli`, plus the net growth of `internal/gitrepo`, `internal/dotgit` and `internal/gitexec` from the merge base | 54,685 at `0e4f21e36` | below 40,000 |
| Engine production lines | the same count for `internal/fabricengine` alone | 34,584 at `0e4f21e36` | at most 17,500 |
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
The test time target rests on the fixtures, which in the remeasure started most of the engine run's git processes, so a cut to 60 tests removes most of the time.
A per-verb absolute process count other than pull's depends on the case a test fixes, so the binding per-verb target is relative to the same case on the before side.

### D2 — One snapshot reader per verb run

Decision: `internal/fabricengine` reads a verb's snapshot through one shared reader, keyed on the core's snapshot fields.

- Each field has one read function in the reader, and no verb supplies its own read closure.
- Within one phase, a field is read once.
  A field asked in a later phase, after a lock was taken, is read again under that lock.
  Within a phase it is read again only when an answer's `Reread` names it.
- The phases stay as PATTERN-fabric-core states them: early refusals before any lock, the rest under the verb's lock, origin only when the rule asks.
- Ref, `HEAD`, upstream, branch and worktree list reads run in-process, through `internal/dotgit` and `internal/gitrepo`'s go-git reads.
- Config reads run in-process only for the repository-local keys fabric writes itself, `remote.*` and `branch.*`.
  go-git's `Repository.Config` reads the repository's own `.git/config` alone,
  while `Repository.ConfigScoped` merges the global and system layers (go-git v5.19.1, `repository.go`).
- The hooks path stays a git read, through a new `internal/gitrepo` typed read running `git rev-parse --git-path hooks`,
  since `core.hooksPath` may come from global or system config.
- A field whose read fetches fetches its side at most once per phase,
  and again only when an answer's `Reread` names it, whatever the cause: a rejected push, or a wait in a core backoff loop such as the origin judge's.
  A fetch of one tip by SHA or ref, as remote teardown makes once per branch, is a separate typed read that this bound does not cover.
- Ahead and behind of two commits, and with it ancestry, is one `git rev-list --left-right --count A...B` per pair (D4).
- The working tree's status stays one `git status` per side and phase it is asked in.
- An exported engine read that no verb runs through `runRule`, such as the run listing's reads, uses the same reader, built for the call.
- A detached child reads its own snapshot under its own lock, as today.

Rationale: The entry's first idea point.
Each verb today keeps its own reader over the old helpers, and pull resolves the same upstream several times and spawns several ancestry and count reads where one count per pair answers them.
Reading again under each new lock keeps the lock's protection against another process's change between phases.

### D3 — One shared runner per action kind

Decision: One registry in `internal/fabricengine` holds one runner per `fabriccore` action kind, and `runRule` takes no runner map from its caller.

- An action carries every input its runner needs: paths, refs and flags.
  A runner reads no verb's steps struct, and the per-verb steps structs, runner maps, `keepingLastError` and `keepingFirstError` go.
- Where two verbs' runners of one kind differ today, the core sets the difference as a field of the action.
- Action kinds that run the same git effect merge into one kind in `internal/fabriccore`.
- A runner's produced facts, such as a new head, go into the snapshot fields the core declares for that action kind, beside its outcome.
  The rule, the inverse action and the verb's result read them there.
- The executor keeps each creation's ownership token in an engine-private store beside the mutation record, keyed by the creation.
  An inverse action names the creation whose token its runner presents to `internal/fabricengine/destroy.go`'s gate.
  The store is new: `Mutations` in `internal/fabricengine/mutation.go` holds no token today.
- Every runner of a destructive kind, a hard reset included, lives in `internal/fabricengine/destroy.go`
  and runs through its gate, which checks containment, ownership, dirtiness and force as today.
- Each runner records in the mutation record the entries today's code records for the same effect, kind for kind.

Rationale: The entry's second idea point: the action list becomes the only git sequence.
Today several verbs each run the same action kind with their own runner.
The guard, token store and mutation record bullets hold PATTERN-fabric-boundary's destruction chokepoint, unchanged.

### D4 — The engine runs git only through the git client packages

Decision: The engine's reader and runners run git only through typed methods of `internal/gitrepo` and read `.git` only through `internal/dotgit`.

- No engine file parses git's output.
  Only two engine files run git through `gitexec`:
  `internal/fabricengine/destroy.go` its destructive git calls, and `internal/fabricengine/housekeeping.go` its `gc` and config writes.
  Every read whose output either file parses today, such as `destroy.go`'s porcelain status and NUL-separated path lists,
  moves to an `internal/gitrepo` typed read like the parsers below.
- No destructive or `gc` method is added to `internal/gitrepo`,
  and the runner registry reaches a `gitrepo` handle's `ResetHard` only from `destroy.go`,
  so `cmd/lym/destructiveguard_test.go` still sees every destructive primitive.
- The engine still reads `gitexec`'s error types and predicates, such as transport failure, to map an error to its outcome class and to read the facts D5's rules take.
- The engine's parsers of porcelain status, worktree list, `ls-remote`, `ls-tree`, `diff-tree` and numstat output move into `internal/gitrepo` as typed reads, or go where an in-process read replaces them.
  A read moved into `internal/gitrepo` removes only a temporary directory it created itself through `internal/lymtemp`,
  such as `WorktreeTreeID`'s index directory.
- `gitrepo.New` is called only in the reader.
  The reader also serves the handles a verb's lock callbacks hold, such as the origin judge's remote-refs hold,
  and any further handle a read opens on a checkout, such as the second handle pull's owed-tips read opens on the code checkout.
  The runner registry takes the reader's handles, so one run opens each repository once per process.
- `internal/gitrepo` gains the ahead and behind count of D2 as one typed read.
  `HasUnpushed`, `HasUnpulled`, `IsAncestor` and `CommitsNotIn` stay for callers outside fabric.
- Fetch, pull and push keep the remote-refs lock through `internal/gitrepo`, as PATTERN-gitrepo-client-boundary states.

Rationale: A thin adapter holds no git plumbing of its own, and typed reads in one client package are shared by every verb.
This departs from the entry's list, which names the git output parsers among the rules to move into the core.
A parser of git's text is I/O adaptation, not a rule: kept in the core, it would teach `internal/fabriccore` git's output formats,
while `internal/gitrepo` already parses git's output for every caller.
`git rev-list --left-right --count A...B` prints the count of commits only in A, a tab, then the count only in B,
so B is an ancestor of A exactly when the second count is 0.
This was observed on git 2.53.0, the hub's version, in a throwaway repository:
with `main` two commits past a fork and `up` one, `main...up` printed `2	1`, and `main...main~1` printed `1	0`.
The output form is git-rev-list(1)'s `--left-right` and `--count` options.

### D5 — The remaining rules move into the core

Decision: These rules move from `internal/fabricengine` into `internal/fabriccore` as table rows over snapshot fields, with the engine left reading the facts and running the actions:

- origin target selection for a reconcile, from `originTargets` in `internal/fabricengine/originreconcile.go`;
- the pushed-path filter of a records commit, the keep-or-drop choice of `weftPathspecFilter` in `internal/fabricengine/recordsgit.go`, taking the tracked-path matches as read facts;
- the sibling junction census in `internal/fabricengine/junction.go` and its counterpart in `internal/fabricengine/scratchlink.go`, taking each sibling's link facts as read facts;
- the seed-push outcome in `internal/fabricengine/destroy.go`, taking the push's error class, lease answer and listed tip as read facts;
- the remaining choices made from read state in `internal/fabricengine/reconcile.go` (marker settling, warp binding, junction health), the sibling-dirty refusal in `internal/fabricengine/remove.go` and the way-forward choice in `internal/fabricengine/originreconcile.go`.

A refusal's wording and way forward are core data on the refusal, and the engine adds none.

Rationale: The entry's third idea point, and PATTERN-fabric-core's rule that rules sit only in the core.
`fabric-rules-into-core`'s review named the first four.

### D6 — The engine's comments say only what the code does not

Decision: The engine's comments are cut to what the code does not say: a function's contract where its name and signature leave it open, and a non-obvious reason.
`internal/fabricengine/doc.go` documents only the package: the reader, the runner registry, the guard and lock placement, and the seams.
Rule detail that now lives in the core leaves the engine's comments.

Rationale: 7,714 of the engine's 34,584 lines are comment lines, and `internal/fabricengine/doc.go` alone is 757 lines.
D1's line target is not reachable without this cut.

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

### D8 — The git behaviour that may change, and what stays

Decision: The engine's git commands, their order and their count may change.
What a verb leaves stays as it was:

- the refs, worktrees, tags, junctions and files a successful verb leaves;
- which refusals a verb makes and when, by class, each refusal still naming its way forward;
- the error types and sentinels callers outside fabric test with `errors.Is` or `errors.As`;
- the locks a verb takes, the remote-refs lock included;
- the mutation record's entries, kind for kind;
- the archive tag before every teardown of a records branch, the push order of PATTERN-pair-remote, and the housekeeping of PATTERN-fabric-boundary.

An error's message wording may change.
A test outside fabric that asserts fabric's message text changes to assert the error type or sentinel instead.

Rationale: The operator lifted the restructure's ban on changing git behaviour so that runs get cheaper.
This bounds the lift to how git is driven, never what it leaves or which guard holds.

### D9 — The exported API stays

Decision: The names and signatures of `internal/fabricengine`'s exported verbs, handles and types that packages outside fabric call stay source-compatible in this task.
`internal/fabriccli` changes only where an engine change forces it to.
The rule binds this task alone; `fabric-branch-and-handle` changes the run listing's read signatures after it.

Rationale: About 270 test files across about 55 packages import the engine.
Holding the surface keeps this task inside fabric and lets D7's broad tests run unchanged on both sides of D1.

### D10 — PATTERN entries follow the design

Decision: PATTERN-fabric-core's entry line and its background take D2, D3 and D7:
the engine reads a field once a phase unless the rule asks it again, runs one runner per action kind and has broad flow tests only.
The line drops "fabric's tests import no module above fabric", which PATTERN-fabric-boundary already states and enforces.
The background's Tests section is rewritten to D7.
It drops "A test whose rule a core row covers is deleted from the engine" in favour of the operator's rule, under which a narrow engine test goes whether or not a core row covers it.
A review that asks to restore a narrow engine test then has no rule to cite.
PATTERN-gitrepo-client-boundary's entry line and its background take D4: fabric parses no git output, `gitrepo` and `dotgit` do.

Rationale: The entry's fifth idea point.
The current Tests rule is what led `fabric-rules-into-core`'s review to ask for the narrow engine tests back.

### Added after Discussion (arbiter, 2026-12-01): D1 keeps its line targets and names the cuts that reach them

Decision: D1's line targets stay as D1's table and the D1 criterion state them: fabric's production lines below 40,000 and the engine's at most 17,500. D1's rationale and the Notes for the plan writer name, file by file in internal/fabricengine with each file's lines at 0e4f21e36, the cuts that take the engine from 34,584 to at most 17,500 lines, including the 0.6k to 2.6k lines beyond the current estimates; no line is counted in two estimates, so a comment inside a removed runner counts once. The cuts come from internal/fabricengine alone, and none weakens the reader, lock, guard, mutation-record and test decisions D2 to D8 keep. Where the named cuts reach the bar only by giving up something the record keeps, such as engine comment or doc.go lines that D6's contract-and-reason rule would keep, D1's rationale names what is given up, and the decision that kept it is amended to match. The Open risk's sentences that the estimates fall short of the 17,084-line cut with no source named and that the plan names the cuts closing the gap are replaced by a statement that the named per-file cuts reach the targets, the remaining risk being only that the per-file sizes are estimates.

Rationale: The board entry's title and the record's Goal make fabric shrinking below its pre-restructure size, 40,442 lines, the task's outcome, and the entry asks for reachable targets sized before any run. Lowering the targets to at most 20,100 engine and 42,300 fabric lines, the round-2 finding F1's choice (a), lands fabric above 40,442 and gives up that outcome, a change of what the task is for that neither the entry nor a recorded operator decision makes. F1's choice (b) keeps the entry's outcome and closes the finding by naming the gap's source in the record instead of leaving it to the plan. Keeping every cut inside the engine holds the Scope section and D9.

### Added after Discussion (parent, 2026-12-01): D1's line targets follow the measured floor

Decision: Operator decision (2026-12-01, in chat to the orch): D1's line targets become about 22,000 lines for internal/fabricengine and about 44,000 for fabric as a whole, as the support log's measurement shows; the plan cuts further wherever it can without giving up what D2 to D8 keep. The per-file table is not required in the record.

Rationale: The support log measures a floor of about 18,260 engine lines and a central estimate of about 22,300 under D2 to D8; the earlier 17,500 and 40,000 targets are unreachable without giving up decisions the record keeps, and two more review rounds did not close the gap. The operator chose to adjust the targets rather than the design.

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
- 40,000 lines, not the exact 40,442, keeps a margin below the entry's figure, so a difference in how lines are counted cannot decide the outcome.
- Every decision Q1 to Q8 of the support log's question ledger settles is a self-made pick: D1, D4, D7, D8, D9 and D10.

## Open risks

- D1's line targets rest on explorer estimates of the runner, reader and dead-helper code and of the git client packages' growth, not on a per-file measure.
  The engine estimates, dead helpers included, cut 14.5k to 16.5k lines,
  short of the 17,084 the engine target needs by 0.6k to 2.6k with no source named yet;
  the plan names the cuts that close that gap.
  A landing short of any D1 target fails that target's criterion, and the measurement report states the gap per figure.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 4: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-4-review.md; fixer report: _lym/reviews/discussion/round-4-fixer-report.md.
  - d1-line-targets-unreachable-by-own-sizing (class design, severity BLOCKING, open in rounds 2, 3, 4)
<!-- /lym:carry-over Discussion-Review -->

## Acceptance criteria

- D1: `docs/research/speed/fabric-engine-redesign-2026-12.md` (new) states, for the before side and the landed tree, fabric's production lines with the git client packages' net growth, the engine's production lines, the engine's top-level test count, the builder call total, the median of three engine `tier1` package times measured in one session, and the top-level git processes per verb call over D7's broad tests from trace2 with fixture processes left out, each against its target;
  each verb call's processes come from its own trace2 directory, its detached children's processes counted toward it.
- D1: fabric's production lines, counted as D1's table states, are below 40,000, and the engine's are at most 17,500.
- D1: the engine has at most 60 top-level tests, and its builder call total is at most 400.
- D1: the engine's `tier1` package time is at most 40 s, as the report's median.
- D1, D2: with processes assigned to verb calls as D1's table states, no verb call starts more top-level git processes than on the before side, the sum over D7's verb calls is at least 40 percent lower, and pull's fast-forward case starts at most 10.
- D2: within a phase a verb run reads each field once unless an answer's `Reread` names it, and a field asked in a later phase is read again under that phase's lock; D7's pull and push tests show the fetch count per side in the report, each verb call's processes assigned as D1's table states.
- D2: D7's lock interleaving test of a verb whose rule asks a field before and under its lock refuses or acts on the value another process wrote between the two phases.
- D3: Review: `runRule` takes no runner map; one registry holds one runner per action kind; no per-verb steps struct or runner map remains in `internal/fabricengine`.
- D3, D8: D7's broad tests pass on D1's before side and on the landed tree, asserting the refs, worktrees, tags, junctions, files and mutation record entries each verb leaves, and each refusal's class.
- D3: the destruction gate's table-driven tier1 test refuses each of containment, ownership, dirtiness and force through the exported verbs that destroy.
- D4: Review: no file of `internal/fabricengine` parses git output, and only `internal/fabricengine/destroy.go` and `internal/fabricengine/housekeeping.go` run git through `gitexec`; no file of `internal/fabricengine` but `destroy.go` calls `ResetHard` on a `gitrepo` handle, whatever the receiver's name; `gitrepo.New` is called only in the reader; `internal/gitrepo` gains no destructive or `gc` method.
- D4: a tier1 test of `internal/gitrepo` pins the ahead and behind read: counts on both sides of a fork, and a second count of 0 when B is an ancestor of A.
- D5: tier0 table rows in `internal/fabriccore` cover origin target selection, the pushed-path filter, the sibling junction census, the seed-push outcome, the reconcile choices, the sibling-dirty refusal and the way-forward choice; no engine file decides any of them.
- D6: Review: `internal/fabricengine/doc.go` documents only the package, and the engine's comments carry no rule detail that lives in the core.
- D7: `TestEngineTests_StayWithinTheBuilderCallCap` passes with the cap equal to the measured total; every remaining engine test is a broad tier1 test of a list item of D7, `TestEngineTests_StayWithinTheBuilderCallCap` or `TestBuilderCalls`.
- D7: one tier1 test per lock D7 names pins that the verb waits on the held lock and decides on the state written while it waited;
  one tier1 test pins that a verb whose run would use an unsupplied required seam refuses before acting, naming the seam.
- D8, D9: the packages outside fabric that import `internal/fabricengine` build and pass their tests, with only these changes outside fabric: assertions on fabric's message text, each changed to the error type or sentinel, and the `cmd/lym` guard allowlist and pinned-method list updates that a moved, deleted or added file forces.
- D10: Review: PATTERN.md's lines for PATTERN-fabric-core and PATTERN-gitrepo-client-boundary read as `## PATTERN changes` prescribes, and `pattern/PATTERN-fabric-core.md`'s Tests section states D7's rule with no rule that a narrow engine test stays.

## PATTERN changes

- `PATTERN-fabric-core` — changes: Deciding a fabric verb: rules only in `fabriccore`, snapshot to action list, no git or I/O, tested at tier0; `fabricengine` reads a field once a phase unless reread, one runner per action kind, under the verb's locks, broad flow tests only; seams speak fabric's vocabulary.
- `PATTERN-gitrepo-client-boundary` — changes: Running git or writing remote-tracking refs: through `gitexec` and `gitrepo`, raw only at pinned sites; fabric parses no git output, `gitrepo` and `dotgit` do; fetch, pull and push under the remote-refs lock.

## Notes for the plan writer

- The first card adds D7's broad tests with no engine production change, removes the narrow tests they supersede to keep the builder cap, and measures D1's before side.
- `docs/research/speed/fabricengine-spawns-2026-11-09.md` and `docs/research/speed/fabric-core-remeasure-2026-12-01.md` hold the trace2 method and the fixture marker D1's git process count uses.
- The explorers' size estimates behind D1: comment lines about 4.5k off; per-verb runners and steps structs, 6 to 8k, to about 1.5k; per-verb reads, about 4k, to about 1.5k; wrapped helpers left dead, about 2k; D5's rules about 1k out of the engine and 0.6k into the core.
- D4's net growth of the git client packages, about 1k to 1.5k lines, sized from the engine files that hold the parsers at `0e4f21e36`:
  `pushclassified.go` 1,187 lines, `remoteleftover.go` 344, `worktreelist.go` 187, `linechange.go` 125 and `dirtiness.go` 91.
  Most of each is push, probe or refusal flow that D3 and D5 take apart, and `worktreelist.go`'s files-backend reads already live in `internal/dotgit`.
  `refscanner.go`, 675 lines, scans command text, not git output, and moves nothing.
  The estimate adds `destroy.go`'s parsed reads and the new ahead and behind, config-key and hooks-path reads.
- The engine target follows from the fabric target: 17,500 engine lines, 20,101 lines of the other fabric packages, 0.6k of core growth and 1.5k of client growth make about 39,700, below 40,000.
