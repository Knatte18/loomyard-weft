```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guarantee and claim the record makes about existing code, D1–D11 and the two added entries.

**Claims attacked**
- D6: `Queue` and `MemberDeps` nil make the run land alone. Held (`internal/landingshed/deps.go:231`, `:251`).
- D6: a nil `parentlock.Store.Alive` falls through to `ProcessAlive`. Held (`internal/parentlock/store.go:106-125`).
- D6: `newFinalizeAt` sets a `MergeShuttle` and `NewTestDeps` carries an always-alive store. Held (`finalize_integration_test.go:129`, `publish_test.go:92`).
- D6: `tmuxrec.IdleSession` gives a runner that no test drives. Held (`tmuxrec/session.go:82`, `:165`, `:208-216`).
- D6: a closure over the exported calls of a loomcli helper fills `LandLocally`, `ParentOwner` and `HandOver` with no stand-in. **Broken.**
- D6: the narrowed gate gets no flow because loomcli fills `GateNarrowingTrusted` from an unexported source. **Broken.**
- D6: the "gate pass" step runs on production values. **Broken** (no bound is stated).
- D4: `fakeSubstrates` stays for `teardown_test.go`'s pull-request close, a kept standing-fake test. **Broken.**
- D4: git closures and `recordingParentMerger` sit under `fixerrun_test.go` and `prreview_wait_test.go`. **Partly broken.**
- D4: no `seatengine` test runs over tmuxrec. Held (grep found none).
- D5: `hubforge` cycle, and exported names in internal `_test.go` files are visible to the external test package. Held.
- D7: the builder cap counts `gitkit` calls, and `gitkit` does not import `gitrepo`. Held (`scankit/buildercalls.go:18-21`; `go list -deps` found no `gitrepo`).
- D8: the raise trigger "the first card that adds a top-level test" catches every test-count rise. **Broken.**
- D8: a raise drops the cost baselines until landing. Held (`PATTERN-test-speed.md`, raise bullet).
- D9: tier tags map to `LYM_TEST_TIER`, and `requireSameTags` refuses a mixed tag set. Held (`cmd/testtiming/main.go:143`, `:215-250`; `splice.go:34`).
- Constraint: `finalize.go`, `destroy.go` and `pushclassified.go` are on the length ratchet. Held (`cmd/lym/filelength_test.go:37-39`).
- Added entry F3: the branch lacks `7fb00112a` until Finalize merges main. Held. Its bound "stand as written, no wait" is **broken** at the merge.
- Added entry F9: serial runs bound memory until the merge. Held, as the entry itself states.

**Findings**

1. **BLOCKING, design.** `_lym/discussion/decision-record.md:145-146` (D6).
   - **Summary:** The rule "a closure over the exported calls that helper makes" cannot fill `LandLocally` without a hand-written copy of loomcli, and the flow's "ledger landing" step depends on that seam.
   - **Evidence:** `landLocally` (`internal/loomcli/landingdeps.go:928-948`) runs through unexported helpers: `landingParentTarget`, `recordHeldLanding`, `commitRunStatus`, `oldestHeldRecords`, `writeLedgerLanding` (`:950-1000`) and `markPushNow` (`internal/loomcli/pusher.go:182`).
     - A closure that repeats only the exported calls re-sequences loomcli's commit, lock, held-records choice and ledger write by hand.
     - `PATTERN-test-stand-ins` Terms count that as a stand-in: "a function in a seam field" that production gets from another module.
     - D6's fallback covers only "a helper [that] makes no exported call". This helper makes both kinds, so neither branch decides it.
     - Its exported tail, `runpusher.Start`, starts a pusher process unless `EnvSyncOptions` skips push (`internal/runpusher/start.go:90`, `:179`). That process would outlive the test.
   - **Fix:** Decide for `LandLocally`, `ParentOwner` and `HandOver` by name: export the loomcli builder, or end the flow before the hand-off. Drop "ledger landing" from the flow if it ends before the hand-off. Bound the pusher spawn.

2. **MEDIUM, design.** `_lym/discussion/decision-record.md:147-148` (D6).
   - **Summary:** D6's reason to give the narrowed gate no flow is false under its own closure rule.
   - **Evidence:** `gateNarrowingTrustedLookup` makes exported calls only: `gateslot.LoadConfig`, `cfg.NarrowingTrusted` and `cfg.RiskOf` (`internal/loomcli/roundgate.go:87-94`).
     - So a closure can fill `GateNarrowingTrusted` the same way D6 fills the other seams.
     - Only `MemberDeps` depends on an unexported builder: `memberLandingDeps` calls `landingDeps` (`landingdeps.go:444-468`).
     - The narrowed gate is a single-run case (`TestFinalize_ChangeTrustsNarrowing`, `finalize_gate_test.go:1410`).
   - **Fix:** Give the narrowed gate a step in the local-landing flow, or state a true reason it has none.

3. **MEDIUM, design.** `_lym/discussion/decision-record.md:137-140` (D6).
   - **Summary:** The flow's "gate pass" runs on production values, and the production `VerifyCommand` is a nested `lym gate test --wait --gate <key>`. No decision bounds that call inside a tier1 test.
   - **Evidence:**
     - `planVerifySource` (`landingdeps.go:736-745`) passes `gateCallSource` through.
     - `gateCallSource` returns `cfg.GateCall` (`roundgate.go:40-47`).
     - `GateCall` renders `lym gate test --wait --gate <key>` (`internal/gateslot/tiers.go:758-770`), and `verifytree.Verify` runs it (`verifygate.go:201-203`).
   - **Counterexample:** The flow runs inside an outer `lym gate test` that holds a gate slot. It starts a second gate run of the test hub, which waits on slots and needs a built `lym`. D6 does not say which command the flow's gate runs, or what keeps it out of the outer run's slots.
   - **Fix:** State the `VerifyCommand` the flow uses. If it is a key's call written through `configengine.Set`, say so and name the bound on nested gate slots.

4. **MEDIUM, design.** `_lym/discussion/decision-record.md:199-200` (D8).
   - **Summary:** The raise trigger "the first card that adds a top-level test" misses rises the count rule judges.
   - **Evidence:**
     - A package's count includes subtest `Run` calls (`pattern/PATTERN-test-speed.md`, test-count section).
     - A card that adds `t.Run` steps to an existing test raises the count with no new top-level test. Extending `TestFinalize_OverRealHub`, which the Notes name as the flow's start, is one such card.
     - The new package `internal/landingcore` counts base 0 (`internal/gatecli/testcounts.go:141-143`) and has no deletion card, so it stays above its baseline until landing.
     - Either case fails `checkTestCounts` (`testcounts.go:28-55`) unless raised.
   - **Fix:** Trigger the raise on the first card that raises the package's test count, top-level tests and subtest calls alike. Name `landingcore` among the packages raised.

5. **MEDIUM, consistency.** `_lym/discussion/decision-record.md:107` (D4).
   - **Summary:** No standing-fake test builds on `fakeSubstrates`.
   - **Evidence:**
     - The pull-request close test, `TestCloseOpenPullRequest` (`internal/pairteardown/teardown_test.go:1646-1740`), uses `closeRecordingAPI` alone and calls `closeOpenPullRequest` directly.
     - `fakeSubstrates`' `closePR` seam only records call order (`teardown_test.go:210`). The tests that assert on it are `TestTeardown_CallSequence` (`:1246-1248`) and `cancel_test.go:218-222`, both narrow order tests, not GitHub standing fakes.
     - So D4's keep reason is false. D11 would also name a test that does not hold the stand-in.
   - **Fix:** Remove `fakeSubstrates` with the rest, or keep it as a test of wiring no flow reaches, naming the test.

6. **LOW, consistency.** `_lym/discussion/decision-record.md:107` (D4).
   - **Summary:** The keep list puts `recordingParentMerger` under `fixerrun_test.go` and `prreview_wait_test.go`, which declare none.
   - **Evidence:** A tally of the four files found `recordingParentMerger` only in `finalize_gate_test.go` and `finalize_pr_test.go`. `fixerrun_test.go` holds only `fakeFixerSeats`. `prreview_wait_test.go` holds `fakePullRequestAPI` and `fakeVerifyTree`, and D4 removes `fakeVerifyTree` yet does not list it as kept.
   - **Fix:** Name each kept stand-in with the files that build on it, and add `fakeVerifyTree` under `prreview_wait_test.go`.

7. **MEDIUM, decision.** `_lym/discussion/decision-record.md:235` (added entry F3).
   - **Summary:** "Stand as written, wait on nothing" breaks at Finalize's merge of main.
   - **Evidence:** `7fb00112a` is not an ancestor of HEAD: `git merge-base --is-ancestor` printed nothing.
   - **Counterexample:** The gitrepo card reads the files with `git show 7fb00112a:<path>` but edits the branch's older `pushdestination.go` and push tests. Main rewrote the same hunks, so Finalize's merge of main conflicts in those files, and the conflict goes to a resolution session.
   - **Fix:** For the parent: have the run merge main before the gitrepo card, or accept the conflict at Finalize knowingly.

**Tool calls**
1. `cmd/testtiming` tag flags and `requireSameTags`, `gateslot.GateCall`, `runpusher.Start`, the rest of `readTestCounts`, and the ratchet entries. My context lacked the D9 tag handling, the gate call's form, the pusher spawn, the new-package count base and the ratchet lines.
2. `renderGateCall`, the tmuxrec Session `Runner` field, and the spawn guard in `runpusher`'s `start`. My context lacked the rendered `VerifyCommand` text, how `IdleSession` yields a runner, and when the pusher is skipped.

No throwaway repository was created.
