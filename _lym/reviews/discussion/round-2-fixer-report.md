---
dispositions:
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "The landingcore raise names the package by its import path, github.com/Knatte18/loomyard/internal/landingcore, not internal/landingcore as proposed: lym gate baseline raise refuses a directory path (internal/gatecli/baselineraise.go:89-93), and the card has made that directory by then. The reason clause also names the new tests and subtest calls, to match the widened trigger."
  - id: F16
    disposition: fixed
---

# Round 2 fixer-report — decision record

## Changes

- **F14 (fixed, choice (1) with choice (3)'s nil `VerifyCommand`).**
  D6's landingshed bullet now lists the flow's steps as Finalize's merge, guarded fast-forward and the records hand-off of a landing with no ledger seam, dropping gate pass and ledger landing.
  It leaves `LandLocally`, `ParentOwner`, `HandOver`, `OwnedElsewhere` and `AdoptSubject` nil with `PushSkipped` false, and states why the flow ends at `pushParent`'s records branch and starts no pusher process.
  `VerifyCommand` stays nil, so no gate runs; the ledger hand-off and gate pass tests in `finalize_handoff_test.go`, `finalize_test.go` and `verifygate_integration_test.go` stay as wiring tests.
  The closure sentence and the sentence on a helper with no exported call are gone.
  The narrowed-gate reason now says a narrowed gate is a gate run the flow leaves out, though its lookup makes only exported `gateslot` calls.
  D6's rationale states that a seam `loomcli` fills through an unexported helper is left nil, and why a closure would be a stand-in.
  The D6 acceptance criterion names the nil seams.
  D4's and D7's lists of wiring tests no flow reaches now name the gate pass and the ledger hand-off too.
  Unverified fact read: `finalize_handoff_test.go:37-41` asserts the call order `merge,pattern,land`, so it fails when the `LandLocally` call breaks.
- **F15 (fixed differently, see the reason above).**
  D8's raise trigger is the first card that raises the package's test count, by a top-level test function or a subtest call, as `PATTERN-test-speed` counts them.
  A sentence adds the `internal/landingcore` (new) raise at a merge-base count of 0, holding until the landing.
- **F16 (fixed, the review's keep choice).**
  D4 names each kept stand-in with the files that build on it: `recordingParentMerger` under `finalize_gate_test.go` and `finalize_pr_test.go`, the git closures under `finalize_gate_test.go` and `prreview_wait_test.go`, and `fakeVerifyTree` under `prreview_wait_test.go`.
  `fakeSubstrates` stays only as a wiring test of the pull-request close's place in the call order, naming `TestTeardown_CallSequence` and `TestEndForCancel`, with the close itself left to `TestCloseOpenPullRequest` over `closeRecordingAPI`.
  D11's rows and the D4 criterion are worded generically ("naming them"), so they follow D4 without an edit.

No test was added or changed: the target is the decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW, D8's reason clause naming only top-level tests: fixed (it now names the new tests and subtest calls).
- fix-claims: no findings.
- fix-proposal, MEDIUM, removing `fakeSubstrates` outright leaves the inline close in `Teardown` and `EndForCancel` untested and contradicts D7: fixed. The first fix removed `fakeSubstrates` outright and moved the close order into a D3 row; I switched to the review's other choice, keeping it for the two order tests as wiring no flow reaches.
- fix-way-forward, MEDIUM, the verb refuses `internal/landingcore` as a directory path: fixed (D8 names the import path); recorded as F15's fixed-differently reason.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
