---
round: 2
exclude_lenses: []
focus:
  - "D6's landingshed flows: can each flow, the batch and narrowed-gate cases included, get a real Deps with no new stand-in? Check what fills Deps.MemberDeps (the unexported memberLandingDeps in internal/loomcli/landingdeps.go), ChangedPaths, TaskHead and GateNarrowingTrusted, who writes the member's queue entry (landingqueue.Store.Join), how liveness is decided (landingqueue.Store.Live), which builder the flows start from (newFinalizeAt over landingshed.NewTestDeps sets a shedfake.MergeShuttle), and whether D5's external test package can reach all of it."
  - "D4 and D11 stand-ins: is every kept or removed stand-in backed by what the tree holds? Check the PR session tests in internal/landingshed/prreview_session_test.go (real shuttleengine.Runner over tmuxrec), the recordings under internal/testkit/ghrec, the fixer seat fakes, and whether each inventory row state D11 names is true of a stand-in that standing-fake tests still use (the git closures, recordingParentMerger, fakeSubstrates under teardown_test.go)."
  - "D7, D8 and D9 gates: does the card order pass each run's gates? Check the test-count rule in pattern/PATTERN-test-speed.md against flows, rig tests and cap tests landing before the deletion cards, what lym gate baseline raise drops, and whether gitrepo's builder-cap treatment rests on a true reason (scankit.RequireFixtureBuilderCap counts internal/gitkit calls)."
  - "D1 and D3 rule moves: is every rule named for a move still decided inline or in engine code and held only by a broad flow? Check internal/fabricengine (weftAnchorStop and upstreamAnchorStop in anchorstop.go among others), and the queue choices in internal/landingshed and the push classifiers in internal/gitrepo that are already pure and tier0-tested."
---

All four lenses raised a finding at MEDIUM or worse, so none is excluded.
