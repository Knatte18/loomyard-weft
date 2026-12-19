---
round: 3
focus:
  - "D6 landingshed local-landing flow in decision-record.md (the bullet, its rationale and its acceptance criterion): can every step it names be built from Deps with no stand-in as PATTERN-test-stand-ins defines one? Check what it says for LandLocally, ParentOwner, HandOver, OwnedElsewhere, AdoptSubject, PushSkipped and VerifyCommand against internal/landingshed/finalize.go (pushParent), finalize_handoff.go, finalize_owner.go and verifygate.go, and against loomcli's landLocally (internal/loomcli/landingdeps.go), which also reaches runpusher.Start."
  - "D6: does the flow start any process that outlives the test, such as a runpusher pusher or a nested lym gate test call from VerifyCommand (internal/loomcli/roundgate.go), and if so what bounds it? Is the stated reason for leaving the narrowed gate without a flow true?"
  - "D6: for any step the flow no longer covers, does the record name the existing tests that still fail when that step breaks, for example the ledger hand-off tests in finalize_handoff_test.go and finalize_test.go?"
  - "D8 test-count raise: does its trigger cover every way PATTERN-test-speed counts a test (top-level functions and subtest calls), and the new internal/landingcore package, which counts 0 at the merge base and has no deletion card (internal/gatecli/testcounts.go)?"
  - "D4, D11 and the D4 acceptance criterion: does each stand-in named as kept have a test that really builds on it, under the file named? Check fakeSubstrates (internal/pairteardown/teardown_test.go, cancel_test.go; TestCloseOpenPullRequest uses closeRecordingAPI alone), recordingParentMerger, the git closures and fakeVerifyTree (finalize_gate_test.go, finalize_pr_test.go, prreview_wait_test.go, fixerrun_test.go)."
---
