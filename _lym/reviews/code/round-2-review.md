---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: scope
    location: docs/research/test-git-call-sources.md:29
    summary: The package's tier1 git calls fall from 8,476 to 5,464, about 36 percent, short of the halving the board entry's Done when asks for, and no ruling in the decision record drops that bar
    fix: "The bar is a tier1 git_calls figure for internal/battencli at or below 4,238, half of the 8,476 baseline (lym gate report --slug battencli-broad-flow-tests, package_costs; the baseline is filed under tier 2, and the package has no tier2 or tier3 test, so it covers the same tests). The latest record, measured 2026-12-19T13:29:54 by the code-burler-fix call after the last commit, gives 5,464, so 1,226 more git calls must go. The parent ruled the halving in scope, so the fixer folds further flows until a verify run reports 4,238 or less, and then updates the figure in docs/research/test-git-call-sources.md line 29, the matching outcome sentence in docs/research/README.md line 598 and the To check bullet of _lym/landing/summary.md, all three to the same new figure. Candidates read in this round that still build fixtures of their own: (1) internal/battencli/teardownflow_integration_test.go holds four top-level tests that each copy a hub: TestTeardownFlow_ResumesEveryHaltedRemovalOfOnePair and TestTeardownPushSeams_PushesOffSkipThePairAndAPushWakesThePairsPusher each copy taskHub. The push-seams test fakes Remove, so its pair stands, and it could run first over the teardown flow's copy if it then clears the pushledger landing entry it records at line 271 and the push-now mark before the removal steps. (2) Four tests copy the plain shape hubforge.Shape{Anchor: \".\"}: createflow_integration_test.go:65, passgate_integration_test.go:30, landpull_integration_test.go:46 and teardownflow_integration_test.go:292. (3) pairflow_integration_test.go:59, runshedflow_integration_test.go:85 and readoptflow_integration_test.go:115 each copy taskHub, and teardownflow_integration_test.go:151 copies taskBenchHub. (4) catchupflow_integration_test.go:447 copies threePairHub once per corruption row by design. Unverified: how many git calls a copy or a pair build costs, since the parent's decision forbids filtered measurement calls, so it is unverified that folding these candidates reaches 4,238. If a verify run after folding them still reports more than 4,238, the fixer says so with the measured figure in the change description's To check section, and the parent either accepts that figure and drops the halving bar with a ruling or keeps the bar with further flows merged."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [BLOCKING] The git-call fall stops at 36 percent against the halving the board entry asks for

**Location:** docs/research/test-git-call-sources.md:29

**Issue:** The board entry's Done when asks the package's git calls per tier run, as `lym gate report` gives them, to fall by at least half.
`lym gate report --slug battencli-broad-flow-tests` puts the baseline at 8,476 git calls and the latest tier1 record, measured after the last commit, at 5,464.
That is a fall of about 36 percent; the bar is 4,238 or less.
The decision record has no `## Rulings` section and no `Added after Discussion` entry that drops the bar, and the parent ruled F1 in scope.
The figures agree everywhere they appear: the study's preamble (line 29), the index entry in `docs/research/README.md` (line 598) and the To check bullet of `_lym/landing/summary.md` all give 8,476 and 5,464.
The study stays `open`, and the change description does not claim the bar is met.
The defect is the unmet bar, not inconsistent wording.

## Prior findings checked

- F2: `cancelflow_integration_test.go:129-130` now copies `threePairHub` before `boardkit.InstallReplay`.
  The other installers take their copies first too.
  `beamflow_integration_test.go:111-112` and `:561-562` copy first, and so does `readoptflow_integration_test.go:115`, ahead of the subtests at 242 and 338.
  `createflow_integration_test.go:65` copies its hub ahead of `InstallWorktreeSeam` at 403 and copies no other.
- F3: the figures now agree across the study, its index entry and the change description (see F1).
- F4: `seedBeamFlowBoard` seeds `bgroup` under `b` with task `nested`.
  The flow asserts `nested` is listed with no pair (line 401) and names it among the open entries (line 411).
- F5: `landpull_integration_test.go:46` copies one hub for every row, and each row's cleanup restores origin's URL, both branch refs, the prime's HEAD and the landing entry.
- F6: `catchupflow_integration_test.go:334` registers the URL restore as a cleanup.
- F7: `readoptflow_integration_test.go:149` registers each URL restore before the set-url.
- F8: `catchupflow_integration_test.go:227` reads the tip, and the cleanup at 237-240 restores the ref after removing the lock.
- F9: `dobbyflow_integration_test.go:353-357` removes the state record at cleanup.
- F10: `teardownflow_integration_test.go:118-120` and the change description's design decisions both say the run exercises only the local-and-remote state.
- F11: `wire_test.go:781-782` names `TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun`.

## Rejected

- Hub copies per test in `teardownflow_integration_test.go` and the other flow files: each top-level test is one flow over one copy, which is the change's stated design.
  The per-row copies left, the catch-up corruption rows, carry their reason in the test doc (lines 405-407) and in the change description.
  These copies count as candidates under F1 only.
- `TestHubCatchUpFlow_PushesTheScopeAndHandsOwedPushesToThePusher` keeps the ghost directory and ends the push step with the prime's records diverged.
  The test says so in its comments (lines 177 and 255-256), and the only step after the push step, the wired resume, reads no records tip.
