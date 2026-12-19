---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: decision
    location: internal/battencli/inprocess.go:84
    summary: The diff gates only the catch-up and verdict fetches of an in-process pass, while the board entry asks that a running pass's own git and GitHub calls be held; the record carries a ruling that accepts the narrowing but no Added after Discussion entry, which a held finding needs to close
    fix: "Leave the code in place and defer this finding to the run's parent. The parent already ruled on it (arbiter-r1-ed4690: accept the narrowing as a gap, with board task dobby-pass-gate-remaining-calls and board note dobby-pass-pause-followup-ed4690 carrying the rest). The two choices stay the parent's: accept the gap as that ruling does and close the finding, or have the remaining calls built. Neither lies inside the fixer's write surface."
  - id: F2
    carries: F5
    severity: MEDIUM
    class: scope
    location: internal/pairteardown/handover.go:151
    summary: The F5 fix passes Context into the RunPush given to HandOver, but HandOver never reads push.Context, so a hand-over's network calls stay off the pass's gate on every branch; the change description still claims a hand-over goes out under it
    fix: "HandOver (internal/pairteardown/handover.go:239) reads PrimeRecords, Parent, InsidePair and Notifier of push, never Context. Its network calls go through handles with no carried gate: readOriginBattenStatus calls fabricengine.OriginBattenStatus, whose records.Fetch runs on newSnapshotReader(prime.HubPath, nil) (internal/fabricengine/handover.go:369), and fabricengine.HandOverTips pushes the owed code tip and the owner archive tags through env.reader in runHandOver (internal/fabricengine/handover.go:75). The same holds for both PushRun branches (handover.go:141 and :151) and for the HandOver and readOriginBattenStatus calls of HandOverOwnedElsewhere (handover.go:317 and :329). Two choices. (a) Carry the gate: add a Context context.Context field to fabricengine.HandOverRequest, set it from push.Context in HandOver, and have runHandOver set the reader's network field to it when non-nil, as FetchPairTips does; give OriginBattenStatus a ctx parameter that sets reader.network the same way, and pass push.Context from readOriginBattenStatus. Unverified: how handOverRead.reader() builds its snapshotReader (not read), and whether HandOverTips takes a process-wide pauserecord.Admit that would also need AdmitContext. (b) Keep the code as it is and correct the claim: in _lym/landing/summary.md drop \"and a hand-over\" from the battencli bullet under ## What changes, and add to ## Not covered a hand-over's read of origin's batten record, its owed code tip push and its archive tag pushes."
  - id: F3
    carries: F6
    severity: LOW
    class: design
    location: internal/battencli/passgate_integration_test.go#TestPassNetworkGate
    summary: The new test pins gateNetworkCalls and networkContext called directly, but no test fails when the catch-up seam (wireCatchUpSeams) or the verdict fetch (hubRunVerdict in armAt) stops passing c.networkContext(), or when wire stops calling gateNetworkCalls for an in-process pass
    fix: "In TestPassNetworkGate, add a subtest over copyHub(t, hubforge.Shape{Anchor: \".\"}) that builds c := &battenCLI{} with c.inProcess = &inProcessPass{ctx: pass, stop: stop} where pass is already cancelled, writes a live pauserecord.Entry{Scope: slug} through pauserecord.Update as the cancel subtest does, calls c.gateNetworkCalls(h.Location, slug) and then c.wireCatchUpSeams(h.Location, slug), and asserts errors.Is(err, context.Canceled) for the err of c.catchUp(). With the pass already cancelled, the real PassGate's wait returns at once: WaitUncovered sleeps through sleepOnTimer, which returns ctx.Err() on a done context (internal/pauserecord/hold.go:143). A seam that drops c.networkContext() for context.Background() then runs the fetch ungated and fails the assertion. Unverified: that registerThisMachine, which CatchUp runs between the Bolt pull and the fetch with no gate, succeeds on the copied hub; that the gated call reached first is the Bolt pull or the records fetch was not established; and that the new row fails once the seam's context is replaced."
  - id: F4
    carries: F7
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:56
    summary: The rubric's changed-tests list for this round still names TestTierPurity_UntaggedTestsSpawnNothing in cmd/lym as left unrun by the latest passing verify call, and the change description does not name it among what was not run
    fix: "In _lym/landing/summary.md under ## To check by hand, add a bullet naming TestTierPurity_UntaggedTestsSpawnNothing as not run by the verify call, with the call lym gate test --tier 0 ./cmd/lym -- -run '^(TestTierPurity_UntaggedTestsSpawnNothing)$'. The other way is a passing verify call that runs that test, after which the gate's list no longer names it. Unverified: the fixer's report that a guard step ran the test; .lym/verify/verify-3.log line 17 still reports the test as not run by that call."
prior:
  - id: F1
    status: open
    answer: Held by the parent; the record has no added entry whose title settles it, only ruling arbiter-r1-ed4690, so it is carried as decision.
  - id: F2
    status: resolved
    answer: The ## Not covered section of the change description now names the Land row's pull through Fabric.Pull's process-wide admission.
  - id: F3
    status: resolved
    answer: fetchFailure returns a cancelled fetch before the ListRemote probe, and fetchRunForCatchUp returns it unwrapped, so the pass exits PassExitCatchUpRefused rather than PassExitOriginWait.
  - id: F4
    status: resolved
    answer: awaitHost, AwaitRemoteHost and probeHostWithLsRemote take the call's context, the probe passes pauserecord.NetworkContext, and TestRunGit_AHostProbeWaitsAtTheGateTheCallsContextCarries pins it.
  - id: F5
    status: open
  - id: F6
    status: open
  - id: F7
    status: open
  - id: F8
    status: resolved
    answer: closeUnsentBody closes req.Body on both early returns of RoundTrip.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [MEDIUM] The pass-wide narrowing still lacks a closing record (carries F1)

**Location:** internal/battencli/inprocess.go:84

**Issue:** The arbiter's ruling accepts the narrowing, and the change description's ## Not covered section names the calls that stay unheld.
The held-finding rule closes the finding only by an added entry's title, and no entry was added since round 1, so it is carried for the parent.

### [MEDIUM] A hand-over still goes out at the process's gate (carries F5)

**Location:** internal/pairteardown/handover.go:151

**Issue:** The round-1 fix adds `Context: push.Context` to the `RunPush` passed to `HandOver`.
`HandOver` never reads that field.
Its origin read goes through `fabricengine.OriginBattenStatus` on a snapshot reader with no network context.
Its pushes of the owed tip and the archive tags go through `HandOverTips`, whose `HandOverRequest` has no context to carry.
So on both of `PushRun`'s hand-over branches, and in `HandOverOwnedElsewhere`, a pause neither holds nor marks a hand-over's calls.
The change description's battencli bullet still lists "a hand-over" among the calls that go out under the pass's gate, and its ## Not covered section does not name it.
Only the owed-commit pushes `HandOverOwnedElsewhere` makes through `pushOwedRunCommits` and `PushRun` carry the gate.

### [LOW] The pass's seams can drop the gate with every test green (carries F6)

**Location:** internal/battencli/passgate_integration_test.go#TestPassNetworkGate

**Issue:** The rows call `gateNetworkCalls` and `networkContext` themselves, and the cancel subtest hands `fetchRunForCatchUp` a context it built itself.
Replacing `c.networkContext()` with `context.Background()` in `wireCatchUpSeams` or at the `hubRunVerdict` call in `armAt` fails no test.
So does dropping the `gateNetworkCalls` call from `wire` for an in-process pass.
`TestWire_PointsTheNetworkGateAtItsSlug` drives only the process-gate branch.
The test now fails when `gateNetworkCalls` stops building the gate, so the gap is narrower than in round 1.

### [MEDIUM] A changed cmd/lym test is not named as unrun (carries F7)

**Location:** _lym/landing/summary.md:56

**Issue:** This round's rubric still lists TestTierPurity_UntaggedTestsSpawnNothing as left unrun by the latest passing verify call, and so does `.lym/verify/verify-3.log`.
The change description does not name the test.
I could not confirm the fixer's report that a guard step ran it.

## Focus answers

- Cancel while a pause holds the catch-up fetch.
  The gate wait in `runCoreWithin` returns `gitexec: git <sub> was held by a pause until its call ended: context canceled`.
  When the remote-refs admission is the call held, `HoldRemoteRefs` returns the same cancel, wrapped with `%w`.
  `fetchFailure` returns it before the origin probe, and `fetchRunForCatchUp` returns it unwrapped.
  `CatchUp` wraps it, `catchUpFailure` takes its default branch, and `passExitCode` answers `PassExitCatchUpRefused` (81).
  The dobby's `passExited` counts that as no failing pass and owes its own catch-up, which carries no gate.
  After the pause lifts, the cancel check still runs first, so no probe blames origin or the local repository.
  The refusal's text ends in "fix the cause it names, then run lym batten run <slug> again", which fits a cancel poorly.
  The dobby neither posts nor counts that text, so this is no blocking finding.
  In `hubRunVerdict`, a cancel of the second fetch, the one through `gitrepo.NewContext(ctx, ...).Fetch()`, is still wrapped as `ErrOriginUnreachable`.
  It needs a pause that starts between the two fetches, so it stays below the blocking bar of an incremental round.
- Network calls carried through the gate.
  The host probe passes the carried gate through `awaitHost` and `probeHostWithLsRemote`, and `AwaitRemoteHost` on the remote-refs path passes it as well.
  `PushRun` gives its own push the gate, but neither hand-over branch is held (F2 above).
  The Land row's pull is not held, and ## Not covered names it.
- Pass wiring tests: see F3 above.
