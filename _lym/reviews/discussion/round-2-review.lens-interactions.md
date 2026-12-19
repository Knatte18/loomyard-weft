```yaml
lens: interactions
outcome: reported
```

Lens: interactions. Pairs of decisions over shared state, checked with each one's paths run while the other is in force.

**Pairs checked**
- D4 × D6 (kept stand-ins under the batch and narrowed-gate wiring tests): held.
- D4 × D7 (standing-fake tests not deleted while no flow reaches them): held.
- D4 × D11 × D4's criterion (`fakeSubstrates` kept "under teardown_test.go's pull-request close"): **broken**, see finding 2.
- D4 ("No new test uses … a stand-in") × D6 (closures over the exported calls of loomcli's helpers for `LandLocally`, `ParentOwner`, `HandOver`): **broken**, see finding 1.
- D6 `Shuttle` as a `tmuxrec.IdleSession` runner × D4: held, since tmuxrec stands in for something outside the repository.
- D6 `parentlock.Store` with nil `Alive` × lock owner naming the test process: held (`parentlock.ProcessAlive`, store.go:94).
- D5 (one rig per package; gitrepo's rig in `package gitrepo`) × D7 (caps through `scankit.RequireFixtureBuilderCap`): held. The cap counts call sites, so each rig builder counts once (buildercalls.go:71-100). gitkit does not depend on gitrepo.
- D5 × D6 (gitrepo's rig replaces `gogit_test.go`'s builders, yet D6 keeps `gogit_test.go`): held.
- D7 caps × D8 count raise: held.
- D8 (raise triggered by the first card that adds a top-level test) × D6 (flows with `t.Run` steps, starting from `finalize_integration_test.go`) × D9 order: **broken**, see finding 3.
- D8 before/after figures × D9 order: held.
- D8 × D2 (new package `landingcore`, no merge-base count): partly broken, folded into finding 3.
- "Added after Discussion" F3 entry × D3 push-destination move × D6/D7 gitrepo push fold: **broken**, see finding 4.
- "Added after Discussion" F9 entry × D9: held.
- D2 × Constraint `PATTERN-file-length` (`finalize.go` shrinks, so its ratchet entry drops in the same change): held.
- D2 × D10 (leaf section and import test): held.
- D1 fabricengine "no flow is cut" × D7 "cap lowered to its post-cut count" × its criterion "no higher than before": held.
- D3 fabriccli rules into fabriccore × D4's split of `anchorFake`'s seams: held.
- D6 kept tests (`parity_test.go`, `gogit_test.go`, `requiredseams_integration_test.go`) × D7 deletion: held.

**Findings**

1. **BLOCKING, design.** `_lym/discussion/decision-record.md:145`. D6 fills `LandLocally`, `ParentOwner` and `HandOver` with test closures over the exported calls their loomcli helpers make. That breaks D4's "No new test uses a standing fake or a stand-in". It also leaves the flow's named "ledger landing" step without a stand-in-free way to build it.
   - Evidence: `landLocally` (internal/loomcli/landingdeps.go:928-948) reaches the ledger only through unexported helpers: `landingParentTarget`, `recordHeldLanding`, `commitRunStatus`, `oldestHeldRecords`, `writeLedgerLanding` (landingdeps.go:899, 950-1000) and `markPushNow` (pusher.go:182).
   - A closure that repeats some of those calls is a hand-written seam function in place of what loomcli fills in production. `pattern/PATTERN-test-stand-ins.md` defines that as a stand-in ("a function in a seam field").
   - `landLocally` also calls `runpusher.Start` (via `runpusher.RestartPusher`, start.go:141), which starts a pusher process.
   - D6's either-or rule ("closure over the exported calls … / a seam whose helper makes no exported call ends the flow short") does not cover a helper that makes both exported and unexported calls.
   - Without `LandLocally`, `decideHandOff` takes the records-push path, not the ledger (finalize.go:1014-1029).
   - Fix: either have loomcli export its landing-seam builder for the flow to use, or drop "ledger landing" from the flow and leave the `LandLocally` step to its existing tests. State whether the flow may start a pusher process.

2. **MEDIUM, consistency.** `_lym/discussion/decision-record.md:107`. D4 keeps `fakeSubstrates` "under teardown_test.go's pull-request close", but no standing-fake test builds on it.
   - Evidence: `TestCloseOpenPullRequest` (internal/pairteardown/teardown_test.go:1646-1740) uses `closeRecordingAPI` and calls `closeOpenPullRequest` directly, with no `fakeSubstrates`.
   - The pull-request close that does sit on `fakeSubstrates` is its `closePR` order recorder (teardown_test.go:210, 1246) inside `TestTeardown_CallSequence`, and that test is no GitHub standing-fake test.
   - So D4's keep clause contradicts its own criterion (decision-record.md:273: no stand-in D4 removes "bar one a kept standing-fake or wiring test builds on"), and D11's row for it would name the wrong test.
   - Fix: either remove `fakeSubstrates` fully, or name `TestTeardown_CallSequence`'s PR-close order as a wiring test no flow reaches. Correct D11's row to match.

3. **MEDIUM, design.** `_lym/discussion/decision-record.md:199`. D8 triggers the raise only on "the first card that adds a top-level test", but the gate counts subtest calls too.
   - Evidence: pattern/PATTERN-test-speed.md:416 says a package's count is "the top-level test functions and subtest calls"; `checkTestCounts` in internal/gatecli/testcounts.go:28-50 fails on `head > base`.
   - D6 builds flows "with `t.Run` steps", and the Notes start landingshed's flow from `finalize_integration_test.go`. A card that adds steps to an existing test raises the count with no new top-level test, and the gate then fails that card.
   - `internal/landingcore` has no merge-base count and no deletion card, so the clause "before its deletion card lands" does not plainly cover it.
   - Fix: trigger the raise on the first card that raises the package's count (top-level tests or subtest calls), and name `landingcore` as raised by its first card.

4. **MEDIUM, design.** `_lym/discussion/decision-record.md:235`. The F3 entry has the gitrepo card move push-destination choices as commit 7fb00112a left them, but this run's tree holds the files from before that commit until Finalize merges main.
   - The card would write moved code and tests against a file version its own tree lacks. Its card gate builds the old `pushdestination.go`, and Finalize's merge of main meets both edits to `pushdestination.go` and the push tests.
   - Neither D3 nor the entry says the run merges main before that card.
   - Fix: in D3's gitrepo bullet, state that the gitrepo push card first merges the parent branch, which PATTERN-test-speed's cost way forward names, so 7fb00112a is in its tree.

Tool calls: none. Throwaway repositories created: none.
