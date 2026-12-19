---
verdict: BLOCKING
findings:
  - id: F14
    carries: F1
    origin: handler
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:145
    summary: "D6's local-landing flow still has no stand-in-free Deps for the steps it names. The rule for seams loomcli fills through unexported helpers covers only a helper with exported calls (repeat them) or one with none (end short). loomcli's landLocally (internal/loomcli/landingdeps.go:928) makes both kinds. It reaches the ledger through the unexported landingParentTarget, recordHeldLanding, commitRunStatus, oldestHeldRecords and writeLedgerLanding (:899, :950-990) and markPushNow (internal/loomcli/pusher.go:182), then calls runpusher.Start, which starts a pusher process (internal/runpusher/start.go). A closure repeating those calls is a hand-written copy of loomcli in a seam field, which PATTERN-test-stand-ins defines as a stand-in, so the flow's ledger landing cannot be built as D6 states it. The flow's gate pass has the same gap. The production VerifyCommand is gateslot's GateCall, a nested lym gate test --wait --gate call (internal/loomcli/roundgate.go:40-47), and D6 names neither the command the flow runs nor a bound on it. D6 also gives a false reason for leaving the narrowed gate without a flow: GateNarrowingTrusted's lookup makes only exported gateslot calls (roundgate.go:87-94)."
    fix: "In D6's landingshed bullet (decision-record.md:137-153), D6's rationale (:166-170) and the D6 acceptance criterion (:275), make five changes. (1) Replace the sentence that fills each other seam with a closure over the exported calls of its loomcli helper. In its place, state that the flow leaves LandLocally, ParentOwner, HandOver, OwnedElsewhere and AdoptSubject nil, with PushSkipped false. With LandLocally nil, decideHandOff (internal/landingshed/finalize_handoff.go:28) takes the records branch of pushParent (internal/landingshed/finalize.go:1014-1029), and the nil owner seams are skipped (internal/landingshed/finalize_owner.go:83, :92, :108, :135). So the flow ends at that branch, starts no pusher process, and the ledger hand-off stays with its existing tests as wiring no flow reaches, on D4's and D7's terms. (2) Drop ledger landing from the flow's list of steps. (3) State the flow's VerifyCommand. Either leave it nil, so gateCall reports no command (internal/landingshed/verifygate.go:292) and no gate runs, drop gate pass from the flow's steps, and keep the gate wiring in verifygate_integration_test.go. Or name the nested lym gate test call the flow runs and the bound that keeps it out of the outer gate run's slots. (4) Replace the claim that loomcli fills GateNarrowingTrusted from its unexported verify source with the true reason the narrowed gate has no flow: its lookup makes only exported gateslot calls (internal/loomcli/roundgate.go:87-94), so the reason is the gate run that choice (3) leaves out. (5) Drop the sentence about a seam whose helper makes no exported call, which no seam of the chosen flow then needs. If the writer instead keeps the ledger landing in the flow, D6 must name an export of loomcli's landing seam builder for the flow to call, and state how the flow keeps runpusher.Start from leaving a pusher process behind. Unverified for that choice: that an exported loomcli builder runs in landingshed's external test package with no import cycle and no live strand. Unverified for choice (1): that the ledger hand-off tests in finalize_handoff_test.go and finalize_test.go still fail when that step breaks."
  - id: F15
    carries: F5
    origin: lens:bound-breaker
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:199
    summary: "D8 raises a package's test count only from the first card that adds a top-level test. The gate's count also includes subtest calls (pattern/PATTERN-test-speed.md, test-count section), and checkTestCounts fails any head count above the base (internal/gatecli/testcounts.go:28-50). So a card that adds t.Run steps to an existing test fails with no raise. One example is extending TestFinalize_OverRealHub, which the Notes name as the start of the flow. Separately, internal/landingcore (new) has a merge-base count of 0 because readTestCounts counts only files renamed into a new package. It also has no deletion card, so D8's phrase about a rise before the deletion card lands does not cover it."
    fix: "In D8 (decision-record.md:199-200), replace the words the first card that adds a top-level test of the package, a row card's table test included, with: the first card that raises the package's test count, by a top-level test function or a subtest call, as PATTERN-test-speed counts them. Then add one sentence: internal/landingcore (new) counts 0 at the merge base, so the card that adds its first test raises it with lym gate baseline raise internal/landingcore --reason <why>, and the raise holds until the landing."
  - id: F16
    carries: F8
    origin: lens:interactions
    severity: MEDIUM
    class: consistency
    location: _lym/discussion/decision-record.md:107
    summary: "D4 keeps fakeSubstrates for teardown_test.go's pull-request close, and D11 would name that test in its row. No standing-fake test builds on fakeSubstrates. TestCloseOpenPullRequest (internal/pairteardown/teardown_test.go:1646) builds only closeRecordingAPI and calls closeOpenPullRequest directly. The pull-request closes that fakeSubstrates records come from its own closePR order seam (teardown_test.go:210), asserted in TestTeardown_CallSequence (:1246) and TestEndForCancel (internal/pairteardown/cancel_test.go:218). The same sentence also puts the stand-ins under the wrong files. recordingParentMerger appears only in finalize_gate_test.go and finalize_pr_test.go. fixerrun_test.go declares only fakeFixerSeats. prreview_wait_test.go builds on fakeVerifyTree, which D4 removes and does not list as kept."
    fix: "In D4 (decision-record.md:107), drop the words fakeSubstrates under teardown_test.go's pull-request close. Then do one of two things. Either list fakeSubstrates among the pairteardown stand-ins removed outright. Or keep it as a test of wiring no flow reaches, naming TestTeardown_CallSequence's pull-request close order and TestEndForCancel. Rewrite the rest of the sentence so it names each kept stand-in with the files that build on it: recordingParentMerger under finalize_gate_test.go and finalize_pr_test.go; the git closures under finalize_gate_test.go and prreview_wait_test.go; fakeVerifyTree under prreview_wait_test.go. Make D11's rows (decision-record.md:226-228) and the D4 acceptance criterion (:273) name the same tests."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
  - id: F3
    status: resolved
    answer: "Settled by the added entry titled: Added after Discussion (arbiter, 2026-12-19): D3's push-destination moves stand over the landed push tracking writes (F3)"
  - id: F4
    status: resolved
  - id: F5
    status: open
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
    answer: "Settled by the added entry titled: Added after Discussion (arbiter, 2026-12-19): D9's redundancy runs go ahead serially with no wait (F9)"
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

### [BLOCKING] D6's local-landing flow cannot build its named steps without a hand-written copy of loomcli

**Location:** `_lym/discussion/decision-record.md:145` (D6 landingshed bullet, its rationale and its criterion)

**Issue:** Round 1's F1 took the branch that drops the batch and narrowed-gate flows, and that part holds.
`Queue` and `MemberDeps` nil make the run land alone (`internal/landingshed/deps.go:231`, `:251`).
A nil `parentlock.Store.Alive` falls through to `ProcessAlive` (`internal/parentlock/store.go:106-125`).
`tmuxrec.IdleSession` gives a runner no test drives.

The fixer left one question unverified: whether `LandLocally`, `ParentOwner` and `HandOver` make exported calls a closure can repeat.
The answer is that they make exported calls and unexported calls together, and D6's either-or rule covers neither mix.
`landLocally` reaches the ledger only through unexported loomcli functions, then starts the pair's pusher process through `runpusher.Start`.
A test closure that re-sequences the lock, the status commit, the held-records choice and the ledger write is a seam function written by hand in place of what loomcli fills.
`pattern/PATTERN-test-stand-ins.md` names exactly that a stand-in, and D6 bars one in a new flow.

The gate pass is the same kind of gap.
The production `VerifyCommand` renders a nested `lym gate test --wait --gate <key>`, and D6 names neither the flow's command nor a bound on it.
D6's stated reason for the narrowed gate is untrue: its lookup is a closure over exported `gateslot` calls.
Every lens and the handler reached this finding independently.

### [MEDIUM] D8's raise trigger misses subtest calls and the new landingcore package

**Location:** `_lym/discussion/decision-record.md:199`

**Issue:** The test count the gate judges includes subtest calls, not only top-level tests.
A card that grows an existing test with `t.Run` steps fails the count check while D8 asks for no raise.
`internal/landingcore` starts from a merge-base count of 0 and has no deletion card, so D8's wording does not reach it.
Round 1's F5 asked for the raise, and its fix left these two cases out.

### [MEDIUM] D4 keeps fakeSubstrates for a test that does not use it, and misplaces the other kept stand-ins

**Location:** `_lym/discussion/decision-record.md:107`

**Issue:** The pull-request close test runs on `closeRecordingAPI` alone.
`fakeSubstrates` only records the close's place in the call order, in two narrow order tests.
D4's keep clause therefore rests on a false premise, and F8's third D11 case would name a test that does not hold the stand-in.
The file list for the landingshed stand-ins kept under standing-fake tests disagrees with what those files declare.

## Rejected

- interactions 4 and bound-breaker 7 (the gitrepo card works from `7fb00112a`'s files while the branch holds the older ones, so Finalize's merge of main meets both edits): this is an arbiter's added entry, and the finding is MEDIUM. An incremental round raises only BLOCKING findings, so it is not raised. The parent may still want to weigh it: `7fb00112a` is not an ancestor of HEAD.
- walkthrough 4 (D3 says the push round's outcome mapping becomes a pure function, but `roundOutcomeOf` in `internal/gitrepo/pushround.go:400` is already pure and has no rows): LOW and new, so below the incremental round's bar. The card gives it rows either way.
- walkthrough 5 (no card is named for writing the cap tests): D7 sets each cap at the count measured after the cut, which places the cap test with or after the package's deletion card. Ordering cards is the plan's job, not a defect of the record.
- bound-breaker 2 and 3 (the narrowed-gate reason and the unbounded gate pass): folded into F14.
- existing-paths 2 (landingcore's raise): merged into F15.
- bound-breaker 6 (the kept stand-ins' file list): merged into F16.

The focus entries were each driven to a verdict.
D6: the batch and narrowed-gate cases are rows, and the local flow's remaining gap is F14.
D4 and D11: `prSessionWorld` over tmuxrec, `ghrec`'s single pull-request-edit recording and the absence of any tmuxrec seat test all hold; `fakeSubstrates` is F16.
D7, D8 and D9: the gitrepo cap's reason holds, since `scankit` counts `gitkit` calls and `gitkit` does not import `gitrepo`; the count raise is F15.
D1 and D3: `weftAnchorStop` and `upstreamAnchorStop` already call `fabriccore`, and none of the engine files D3 names calls it, so that list holds.
