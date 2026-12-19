```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. Run each decision's mechanism end to end on one concrete case.

**Decisions walked**
- D1, depth per package. Case: `fabricengine`, whose `destroygate.go` ownership checks are inline with no `fabriccore` call and are held only by `broadguards_test.go`. They move, and no flow is cut. Purpose met.
- D2, landingcore leaf. Case: Finalize's hand-off choice, `decideHandOff` (finalize_handoff.go:28), which is already pure. It stays, and only inline choices move. Purpose met.
- D3, other packages' rules. Case: the gitrepo push round outcome. `roundOutcomeOf` (pushround.go:400) is already pure and has no rows, but D3 says it "become[s]" a pure function. Purpose met in substance; the wording is off (finding 4).
- D4, stand-ins. Case: `fakeSubstrates`, kept for "teardown_test.go's pull-request close". `TestCloseOpenPullRequest` builds no `fakeSubstrates`. **Not met** (finding 2).
- D5, rigs. Case: the gitrepo rig in `package gitrepo` with exported names that `gitrepo_test` reaches. `gitkit` does not depend on `gitrepo` (`go list -deps` gives 0), so there is no cycle. Purpose met.
- D6, landingshed local-landing flow. Case: `newLandingDeps`, then `NewFinalize`, then merge, gate, `pushParent`, then the ledger landing through `LandLocally`. **Not met** (finding 1).
- D7, caps. Case: the landingshed cap test. The record does not say which card writes it or when the cut count becomes known. Purpose partly met (finding 5).
- D8, figures and raise. Case: a card that extends `TestFinalize_OverRealHub` with `t.Run` steps, which the Notes name as the flow's start. The count rises but no top-level test is added, so no raise is triggered. **Not met** (finding 3).
- D9, redundancy runs. Case: serial `-pkg ./internal/pairteardown` with tier2 into its own `-out` file. Purpose met.
- D10, leaf section. Case: a landingcore section plus a leaf import test. Purpose met.
- D11, inventory. Case: the `fakeSubstrates` row would read "kept only for" a test that does not use it. **Not met** (same defect as finding 2).

**Findings**

1. **BLOCKING, design.** decision-record.md:145–146 (D6 landingshed bullet).
   - Summary: the "closure over the exported calls that helper makes" rule turns `LandLocally` into a test-side copy of loomcli's landing wiring. That copy is a hand-written seam filling that loomcli fills in production, which is a stand-in under PATTERN-test-stand-ins, and it starts a pusher process from a tier1 test.
   - Step by step: the flow's named end state is the "ledger landing". `decideHandOff` takes the ledger path only with `LandLocally` non-nil and `PushSkipped` false (finalize_handoff.go:28–29, finalize.go:1014–1028).
   - loomcli's `landLocally` (landingdeps.go:928–948) makes no ledger write itself. It goes through the unexported `landingParentTarget`, then `recordHeldLanding`, which calls `commitRunStatus`, `oldestHeldRecords` (the `loomcore` choice) and `writeLedgerLanding`, then `markPushNow` (pusher.go:182), then `runpusher.Start` (landingdeps.go:950–988, runpusher/start.go:90).
   - So the helper makes both exported and unexported calls. D6's either/or rule (some exported calls means a closure, none means end short) gives no answer for that mixed case. Taken literally, it asks the test to re-implement about six loomcli functions, lock order and held-records choice included, against "a new flow sets no stand-in" and against PATTERN-test-stand-ins ("a function in a seam field" written by hand when another module fills the seam).
   - `parentOwner` (landingdeps.go:814–845, through `primeOfHub`, `hubgeom.ParentOf` and `boardengine.ReadOwners`) has the same shape.
   - Fix direction: either export loomcli's landing seam builders (or move them below landingshed) so the rig calls them, or end the flow before the ledger hand-off, drop "ledger landing" from its family, and keep the existing tests of that step.
   - Evidence: internal/loomcli/landingdeps.go:928–988, internal/landingshed/finalize.go:1014–1028, internal/landingshed/finalize_handoff.go:28, pattern/PATTERN-test-stand-ins.md (Terms; "An interface the module under test declares…").

2. **MEDIUM, design.** decision-record.md:107 (D4), with D11 at :227.
   - Summary: D4 keeps `fakeSubstrates` "under teardown_test.go's pull-request close". No standing-fake test builds on it.
   - `TestCloseOpenPullRequest` (teardown_test.go:1646–1740) builds only `closeRecordingAPI` and an `open` closure, and calls `closeOpenPullRequest` directly.
   - The pull-request closes that `fakeSubstrates` records are its own `closePR func(string)` seam (teardown_test.go:42, :210), asserted in `TestTeardown_CallSequence` (:1246–1248) and `cancel_test.go:218–222`. Those are narrow call-order tests, not GitHub standing fakes.
   - End state: D4 keeps a removable stand-in on a false premise. D11's row would name a test that does not use it.
   - Evidence: internal/pairteardown/teardown_test.go:39–42, 210, 1246–1248, 1646–1740; internal/pairteardown/cancel_test.go:218–222.

3. **MEDIUM, design.** decision-record.md:199–200 (D8 raise trigger).
   - Summary: the raise fires only on "the first card that adds a top-level test". The gate counts subtest calls too (PATTERN-test-speed: "top-level test functions and subtest calls").
   - A card that grows an existing test with `t.Run` steps raises the count with no new top-level test, and `checkTestCounts` fails it. Examples: `TestFinalize_OverRealHub`, which the Notes call the start of landingshed's flow, or flows "with `t.Run` steps" added to an existing function.
   - Evidence: the background file's test-count section (subtest calls counted), internal/gatecli/testcounts.go:36–49, decision-record.md:135 and :290.

4. **LOW, consistency.** decision-record.md:88 (D3 gitrepo bullet).
   - Summary: "the push round's outcome mapping become[s] pure functions", but `roundOutcomeOf` is already pure. It has no rows: no gitrepo test names it or `pushedRefLines`.
   - It should sit with the classifiers under "already pure, gets tier0 rows where it is".
   - Evidence: internal/gitrepo/pushround.go:400–413; a grep of internal/gitrepo/*_test.go found no references.

5. **LOW, consistency.** decision-record.md:180–181 (D7 caps).
   - Summary: each new cap test caps "at the count measured after the cut", but nothing says which card writes it.
   - D8 has cap tests landing before the deletion cards (D9 order). A cap written then can only hold the pre-cut count and must be lowered again in the deletion card. Otherwise the cap test waits for the deletion card, and the record names neither.

Tool calls:
- Read `decideHandOff` and `pushRecords`, the tmuxrec `Session` struct, and `runpusher.Start`. My context lacked the hand-off choice that decides whether the ledger path runs, and whether `IdleSession` exposes a `Runner`.

I created no throwaway repository.
