---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:30
    summary: The after figures come from a farm run of the tree before the last commit, not from the one tier2 farm call on the branch tip that the board entry's Measure section asks for
    fix: "On the branch tip, run `lym gate test --tier tier2 --host farm ./internal/heddleengine` once. In `_lym/landing/summary.md`, put that run's processes and git calls in the table's after column. Replace lines 30 to 34, which describe the run of the earlier tree, its failed assertion and the unrun fixed tree, with one line saying the after column comes from that tier2 farm run on the branch tip. Delete the `## To check` item about `TestAnchoredHub_RenderAndClone`'s clone step once that run passes. Unverified: that the tier2 run reports the same 329 as this review's tier1 farm run of the three changed tests on the tip, which reported `processes: 329, git_calls: 329`."
---

### [MEDIUM] The after figures do not come from the branch tip

**Location:** `_lym/landing/summary.md:30`

**Issue:** The board entry's Measure section reads "after is one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip."
The description instead says "After is one tier2 run on the farm (septim) of the tree before the last commit" and "The test of the fixed tree has not run yet."
The last commit, `ebf3d64c`, changes only the path the clone step reads, after the clone has run, so the counts are unlikely to move.
The Measure section still asks for the figure from the tip.
This review ran `lym gate test --tier tier1 ./internal/heddleengine -- -run 'TestAnchoredHub_RenderAndClone|TestSeam_PullTakeIn|TestBoltReplayOfHeddleEntries'` on the tip.
It ran on farm host septim: all three tests and their subtests passed, and the cost line read `processes: 329, git_calls: 329`.
That run is tier1 and filtered, so it settles that the fixed clone step passes, but it is not the call the Measure section names.

## Holistic review

The diff is test-only and makes the change the board entry asks for.
It folds `internal/heddleengine`'s hub-building tests into flows that build each hub once, and a failed step ends its flow (`if !t.Run(...) { return }`).
It changes no production code.

Focus entries, each settled:

- **`requireRenderAtPrime` closing `TestSeam_PullTakeIn` against the deleted NoAnchor row.**
  Every rule the row checked is still checked: the exact `Written` list with no warning, each file at the anchor, and an empty `git status --porcelain --untracked-files=all`.
  Earlier steps leave files at the anchor, so the stat checks alone could pass on old state.
  `Render` appends to `Written` only for a file this render writes (`internal/heddleengine/render.go:157-161`), and `Written` must equal `renderedFiles`, so the check cannot pass vacuously.
  The codex-only store still yields all four files: the farm run passed this check.
  Not a defect.
- **`TestAnchoredHub_RenderAndClone` against the deleted clone test and the Anchored row.**
  The Anchored row's checks run unchanged on a `backend` copy, including the not-at-the-root check.
  The clone of the copy's bares sees no uncommitted `heddle.json`, so it renders from the shipped layer, as the old clone of a fresh `NewHub(".")` did.
  The path from the envelope's `anchor` is the path the seam's `Made` event renders to (`EventFor` takes `Anchor` from `l.AnchorPath()`).
  The file must exist in a fresh container and open with `heddleengine.Marker`, so the check cannot pass vacuously.
  The earlier path, built from `hub.Anchor`, failed on the farm, so the clone resolves an anchor other than `backend`.
  That makes the clone step the same check as the old unanchored one.
  The test's doc does not claim the clone is anchored.
  This review's farm run passes on the tip.
  Not a defect.
- **The plain code-remote clone and `pushHeddleFile(hub, …)` standing for another machine.**
  `CloneSecond` shared `h.RecordsBare` and the board branch (`internal/hubforge/hub.go:341-350`), and `pushHeddleFile` already pushes from a clone of its own.
  So both the take-in push and the Bolt-pull push reach the same refs with the same content as before.
  Not a defect.
- **`TestBoltReplayOfHeddleEntries`'s second step on the first step's state.**
  After step 1 pushes, both sides share x="X local" and y="Y origin", and step 2 conflicts on x's text as the old step did.
  Step 1 asserts that no set-aside tag exists, so step 2's exact tag check holds.
  The overview stat could now pass on step 1's state, but the HEAD-equals-upstream check pins the tree to upstream, which holds the overview.
  Not a defect.
- **The description against the Measure section.** See F1.
  The other claims hold:
  - five full hub clones become three: before, `NewHub`, the CLI clone, `CloneSecond` and two template builds; after, the CLI clone and the same two template builds;
  - every rule is kept;
  - top-level tests go from 25 to 24.
- **Header and doc comments.** Each states what its test now does, with no cross-reference or history.
  The headers name the process-global state that keeps both flows from running in parallel.
  Not a defect.

## Rejected

- None of the forks' findings were rejected; the code-correctness and code-affected-set forks raised none.
