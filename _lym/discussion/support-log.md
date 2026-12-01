# Support log — fabric-engine-redesign

## Interview

The session ran autonomously, so no operator answered; each question below was settled by an auto-pick, recorded in the question ledger.

### Turn 1 — exploration

The writer read the board entry, the board, `lym loom peers`, the discussion spec, the Discussion-Review rubric and the PATTERN backgrounds the design touches.
It also read the 2026-12-01 fabric remeasure and the 2026-11-09 spawn report.
Four explorer subagents reported on:

- the verbs' git cost, the in-process reads `dotgit` and go-git offer, and pull's read order;
- `runRule`, the action kinds and the per-verb runners;
- the rules still in the engine, the git output parsers and the prior records;
- the engine test inventory, tiers, recorded times and the builder call cap.

Findings the design rests on:

- `runRule` takes a per-verb `read` closure and runner map.
  28 runner maps register 88 kinds, and `seam_call` and `ref_delete` are each run by ten separate runners.
- Pull resolves the weft upstream three or more times and spawns `IsAncestor`, two `rev-list --count` and two `CommitsNotIn` per side's sides read.
- The engine has 466 tests and 2,001 builder calls, exactly its cap.
  The remeasure shows 64,528 of 69,692 git processes in an engine tier1 run are fixture processes.
- The engine holds 363 call sites of `gitexec.Run*` and `gitrepo.New`, per the entry.
- No board entry or record exists for `fabric-core-net-code-growth`, `fabric-rules-into-core` or `fabric-git-free-core`.
  The entry body and 836cd4121's message are the only sources.
- No `Decision for fabric-engine-redesign:` note is on the board.
- Explorer estimates per verb of git processes on a successful run: add 15 to 30, remove 20 to 40, checkout 8 to 15, cleanup 5 to 10, reconcile 5 to 15, clone 15 to 25, pull 10 to 18, merge and land 15 to 40.

### Turn 2 — a fact pinned by experiment

In a throwaway repository on git 2.53.0, `git rev-list --left-right --count main...up` printed `2	1` for a fork with two commits on `main` and one on `up`, and `main...main~1` printed `1	0`.
D4 rests on it.

### Turn 3 — design settled by auto-pick

Questions Q1 to Q8 of the ledger were settled by auto-pick, and the record was written.

### Turn 4 — lens review

Six forks reviewed the record; every fork returned a report.
Duplicates across lenses are merged below.

- bound-breaker 1 (BLOCKING), walkthrough 7, existing-paths 6: D2's fetch bound broke the origin judge's backoff loop and remote teardown's per-tip fetches — fixed: the bound is per phase and per `Reread` whatever the cause, and a per-tip fetch is a separate typed read.
- walkthrough 1 (BLOCKING), existing-paths 5, bound-breaker 2, interactions 2: read-once-per-run reused a pre-lock value under the lock — fixed: a field is read once per phase and again under each new lock.
- existing-paths 1 (BLOCKING), interactions 4, walkthrough 5: D4 moved destructive and `gc` git calls out of `destroy.go` and `housekeeping.go`, past `cmd/lym/destructiveguard_test.go` — fixed: both files are D4's named exceptions, and `gitrepo` gains no destructive or `gc` method.
- existing-paths 2, bound-breaker 4: D4 barred the engine's error classification through `gitexec` — fixed: the engine still reads `gitexec`'s error types and predicates.
- existing-paths 3: housekeeping against PATTERN-fabric-boundary — fixed with the exception above.
- existing-paths 4: exported reads outside `runRule` and their handles — fixed: they use the same reader, built for the call (D2), and `gitrepo.New` sits only in the reader.
- interactions 3, walkthrough 2: runner results had no place once steps structs go — fixed: produced facts go into core-declared snapshot fields, and ownership tokens stay in the mutation record (D3).
- walkthrough 3, bound-breaker 3, interactions 6: pull's cap of 8 missed the owed-tips count, the reanchor commit and the records fast-forward — fixed: the cap is 10, with each process listed in D1.
- walkthrough 4: adding broad tests first overflows the full builder cap — fixed: the first card removes the superseded narrow tests too (Constraints, Notes).
- interactions 1, bound-breaker 5: the gate and lock tests could not run on the before side — fixed: they drive exported verbs and assert only names on the before side (D7), and the before side is the commit that adds them.
- interactions 5, leanness 3: the D7 criterion contradicted the kept cap guard — fixed: D7 and its criterion name `TestEngineTests_StayWithinTheBuilderCallCap` and `TestBuilderCalls`.
- interactions 7, walkthrough 8: the PATTERN-fabric-core line dropped "seams speak fabric's vocabulary" and said nothing of tests — fixed: the line keeps the seams clause, states broad flow tests, and D10 names the dropped import clause and why.
- walkthrough 6, bound-breaker 6: two `gitrepo.New` sites open each side twice — fixed: the registry takes the reader's handles.
- bound-breaker 7: callers matching fabric's message text — fixed: D8 has such a test assert the error type instead, and each refusal still names its way forward.
- board-scope 1: parsers placed outside the core against the entry's list — fixed: D4's rationale names the departure and its reason.
- board-scope 2: per-verb process targets left relative — partly fixed: pull keeps an absolute cap and the explorer estimates per verb are in turn 1. A per-verb absolute count is rejected, because it depends on the case a test fixes; the relative target over the same case binds.
- board-scope 3: D9 read as freezing `fabric-branch-and-handle` — fixed: D9 binds this task alone.
- leanness 1: Goal's table repeated D1 — fixed: cut, with the before commit named in D1.
- leanness 2: the `fabric-branch-and-handle` open risk restated D9 — fixed: dropped.
- leanness 4: D1's arithmetic — fixed: one line in the rationale, the estimates moved to Notes for the plan writer.
- leanness 5: auto-mode assumptions restated D7 to D9 — fixed: one line referencing them.
- leanness 6: Scope's in-scope list paraphrased the decisions — fixed: one line of phrases with ids.
- leanness 7: Goal restated the operator decisions — fixed: one line naming them.
- leanness 8: the Notes bullet on `runRule` and `pullSteps` duplicated `relevant.md` — fixed: cut.
- leanness 9: tallies in the D3 and D4 rationales — fixed: moved to turn 1.
- leanness 10: D5's process sentence — fixed: cut.

## Rejected alternatives

- **Keep per-verb readers and only memoize reads within them.**
  It cuts repeated reads but keeps the per-verb code the line target needs gone.
- **Memoize a field for the whole run.**
  A value read before a lock would decide under the lock; the lens review showed the race.
- **Move git output parsers into `internal/fabriccore` or a new fabric package.**
  The core would learn git's text formats, and a new package would keep the lines inside fabric; `internal/gitrepo` already parses git output and is shared beyond fabric.
- **Move destructive and `gc` git calls into `internal/gitrepo`.**
  Any package could then call them, and the destruction guard scans only the engine.
- **In-process status through go-git.**
  No timing compares go-git's status with one `git status` on a hub's tree, so the record keeps the one spawn per side and phase D2 states.
- **In-process ancestry walks through go-git.**
  A walk that proves non-ancestry visits the whole history, which PATTERN-gitrepo-client-boundary's background names as go-git's slow case.
  One `rev-list --left-right --count` spawn answers ancestry, ahead and behind together.
- **Change the exported API, such as removing the `Fabric` and `Topology` handles.**
  It touches about 55 importing packages, and the broad tests could not then measure both sides unchanged.
- **Keep the narrow guard and interleaving tests PATTERN-fabric-core keeps today.**
  The operator's engine-test decision drops narrow tests whether or not a core row covers them; one broad test per lock with an exported holder and one table-driven gate test keep the safety cover.
- **Set the line target at exactly 40,442.**
  It leaves no margin below the entry's figure, so a difference in how lines are counted could decide the outcome.
- **An absolute git process target for every verb.**
  The count depends on the case a test fixes, so it compares only against the same case on the before side.

## Review rounds

Rounds 1 and 2 are recorded in their review and fixer-report files under `_lym/reviews/discussion/`.

### Round 3 — per-file sizing of D1's engine target

Measured at `0e4f21e36` over the non-test `.go` files of `internal/fabricengine`, splitting each file into its top-level declarations, each from its doc comment to the next declaration's doc comment.
A line is a comment line when its trimmed text opens with `//`.

| Class | Files | Lines | Comment lines | Code and blank lines |
|---|---|---|---|---|
| Files holding a runner map, with `snapshotread.go` and `originjudge.go` | 28 | 13,689 | 2,411 | 11,278 |
| — of which methods of a per-verb run type, unexported | | | | 4,825 |
| — of which other unexported functions | | | | 4,225 |
| — of which exported declarations, unexported types, vars and consts, package and imports | | | | 2,228 |
| `doc.go` | 1 | 757 | 756 | 1 |
| Every other file | 111 | 20,138 | 4,547 | 15,591 |
| Engine | 140 | 34,584 | 7,714 | 26,870 |

The per-verb run types are `addSteps`, `AnchorChange`'s unexported methods, `boltPullSteps`, `checkoutSteps`, `cleanupRun`, `remoteWarpRun`, `cloneSteps`, `codeTipSettleSteps`, `commitSteps`, `handOverSteps`, `hubPullSteps`, `mergeRun`, `reconcileReader`, `pruneRun`, `pullSteps`, `pushJob`, `reconcileRun`, `teardownRun`, `removeRun`, `replaySteps`, `snapshotReader`, `takeoverLanding`, `takeOverSteps` and `discardSteps`.

The floor, with every assumption but D6's kept comments in the target's favour:

- the other 111 files keep every code and blank line, 15,591, and 40 percent of their comment lines, 1,819, under D6's contract-and-reason rule;
- `doc.go` keeps 60 lines;
- the runner files keep only their exported declarations, unexported types, vars and consts, package and imports, 2,228, with no comment;
- the shared reader and runner registry add no line.

That floor is 19,698 lines.
The named moves out of the other files take it down by about 1,435:
D4's parsers about 375, D5's rules about 235, and about 825 of the 1,179 code and blank lines of the read helper files (`recordsreads.go`, `originreads.go`, `pusherreads.go`, `recordsprobe.go`, `snapshotuncommitted.go`, `codereads.go`, `upstreamrun.go`, `ancestors.go`) that the shared reader replaces.
The D4 and D5 lines in runner files, about 160, are already out of the floor.
At about 18,260, the floor still misses 17,500 by about 760 lines before the shared reader and registry, which the turn-1 explorers sized at about 3,000 lines, add anything.

A central estimate keeps half of the runner files' unexported helpers as the bodies of shared runners and reads, and takes the explorers' 2,000 dead helper lines from the other files, a figure no file list backs:

| Part | Lines after the cut |
|---|---|
| Runner files, net of their D4 and D5 lines | 5,233 |
| Other files, `doc.go` included, net of D4, D5, the read helpers and 2,000 dead helper lines | 14,035 |
| Shared reader, runner registry and token store | 3,000 |
| Engine | about 22,300 |

Fabric's figure is then about 22,300 + 20,101 + 600 + 1,000 to 1,500, 44,000 to 44,500 lines.
That is above both 40,000 and the pre-restructure 40,442.
Cutting every remaining comment line takes off about 2,800 more, which leaves the engine near 19,400.
From the central estimate, reaching 17,500 takes about 4,800 more lines out, or about 1,900 once every comment line is gone.
They would come from files whose code D2 to D8 keep: git effects, locks, the guard, junction and scratch wiring, and records commits.

### Round 4 — the central estimate's runner-files row rechecked

The round-3 row of 5,233 lines for the runner files does not follow from its stated inputs.
Kept exported and type-level lines, 2,228, plus half of the 9,050 unexported helper lines (4,825 + 4,225), 4,525,
less the runner files' D4 and D5 lines, about 160, come to about 6,590.
The other rows stand: the other files keep 15,591 code and blank lines less 375, 235, 825 and 2,000,
plus 1,819 comment lines and `doc.go`'s 60, which is 14,035.

| Part | Lines after the cut |
|---|---|
| Runner files, net of their D4 and D5 lines | about 6,590 |
| Other files, `doc.go` included, net of D4, D5, the read helpers and 2,000 dead helper lines | 14,035 |
| Shared reader, runner registry and token store | 3,000 |
| Engine | about 23,600 |

Fabric's figure is then about 23,600 + 20,101 + 600 + 1,000 to 1,500, 45,300 to 45,800 lines.
The comment lines left in the measured files are the 1,879 kept in the other files and `doc.go`;
the runner files' row keeps none.
Round 3's "about 2,800" names no source beyond these 1,879;
comment lines in the estimated 3,000 lines of reader, registry and token store are not counted here.
Cutting the 1,879 leaves the engine near 21,700.
Reaching 17,500 from this central estimate takes about 6,100 more lines out.
Once those comment lines are gone, it takes about 4,200.
These replace round 3's 1,900 and 4,800, which rested on the 5,233 row and, for the 1,900, on the 2,800 comment figure.
The floor of about 18,260 does not use the row and stands.

## Question ledger

- Q1 (auto-pick, resolved): Which packages does the line target count? — The four fabric packages plus the net growth of `gitrepo`, `dotgit` and `gitexec`, so a move out of fabric does not count as a cut (D1).
- Q2 (auto-pick, resolved): Which line target? — Below 40,000 for fabric and at most 17,500 for the engine, from the estimated composition and the git client packages' estimated growth (D1).
- Q3 (auto-pick, resolved): How are git processes per verb measured, and what is the target? — trace2 over D7's broad tests on both sides with fixture processes left out; no verb call above its before figure, the sum at least 40 percent lower, pull's fast-forward case at most 10 (D1).
- Q4 (auto-pick, resolved): Where do git output parsers go? — Into `internal/gitrepo` as typed reads, or away where an in-process read replaces them (D4).
- Q5 (auto-pick, resolved): Do the destruction gate and lock tests stay? — One table-driven gate test and one test per lock with an exported holder, as broad flow shapes (D7).
- Q6 (auto-pick, resolved): Does the exported API change? — No; it stays source-compatible in this task (D9).
- Q7 (auto-pick, resolved): What git behaviour may change? — Commands, order and count; never end state, refusal classes, error types, locks or the mutation record (D8).
- Q8 (auto-pick, resolved): Which PATTERN entries change? — PATTERN-fabric-core and PATTERN-gitrepo-client-boundary (D10).
