## Goal

Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md

Takes: fabric-tests-flows' landing commit as D1's before side and this part's parent tip as the landed tree; the broad tests' counting-run switch; the trace2 method and `LYM_FIXTURE_GIT` marker of `docs/research/speed/fabricengine-spawns-2026-11-09.md` and `docs/research/speed/fabric-core-remeasure-2026-12-01.md`; D1's line targets of about 22,000 engine and about 44,000 fabric lines
Delivers: the D1 report: fabric's and the engine's production lines with the git client packages' net growth, the engine's top-level tests, the builder call total, the median of three engine tier1 package times with both sides measured in one session, and the top-level git processes per verb call from per-call trace2 directories with fixture processes left out and detached children counted toward their call, pull's and push's fetches per side among them, each against its target
Exports: docs/research/speed/fabric-engine-redesign-2026-12.md

## Scope

The part changes these packages:

- docs/research/speed (about 300 changed lines)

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

- D1's line targets rest on explorer estimates of the runner, reader and dead-helper code and of the git client packages' growth, not on a per-file measure.
  The support log measures a floor of about 18,260 engine lines and a central estimate of about 22,300 under D2 to D8,
  so the engine target of about 22,000 leaves little margin; no per-file table of cuts is required.
  A landing short of any D1 target fails that target's criterion, and the measurement report states the gap per figure.

## Acceptance criteria

- D1: `docs/research/speed/fabric-engine-redesign-2026-12.md` (new) states, for the before side and the landed tree, fabric's production lines with the git client packages' net growth, the engine's production lines, the engine's top-level test count, the builder call total, the median of three engine `tier1` package times measured in one session, and the top-level git processes per verb call over D7's broad tests from trace2 with fixture processes left out, each against its target;
  each verb call's processes come from its own trace2 directory, its detached children's processes counted toward it.
- D1: fabric's production lines, counted as D1's table states, are about 44,000 at most, and the engine's about 22,000 at most.
- D1: the engine's `tier1` package time is at most 40 s, as the report's median.
- D1, D2: with processes assigned to verb calls as D1's table states, no verb call starts more top-level git processes than on the before side, the sum over D7's verb calls is at least 40 percent lower, and pull's fast-forward case starts at most 10.
- D2: within a phase a verb run reads each field once unless an answer's `Reread` names it, and a field asked in a later phase is read again under that phase's lock; D7's pull and push tests show the fetch count per side in the report, each verb call's processes assigned as D1's table states.
