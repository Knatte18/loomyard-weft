---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Commits f031cdc97 and bd5882838 delete the TransportFailure row and turn the one-row table into the plain TestReplay_FailsABodyReadWithTheTextTheClientReadWhenRecorded; _lym/landing/summary.md line 24 now reads \"a failed read of an answer body is recorded as the bare cause\"."
---

The review range is `git diff e52cf71004600e78ce6aa3ea229c095ab8a5a541..HEAD`, read through the diff pieces and the commit log over the same range.
This round is incremental, and the changes file lists `internal/testkit/ghrec/recordings_test.go` alone.
`lym gate test ./internal/testkit/ghrec` passed in tier0: 11 tests passed, none failed.
The one skip is the tier3 test, as expected.

## Focus answers

- **Each case pins behaviour no other test covers.**
  The test the focus names is now `TestReplay_FailsABodyReadWithTheTextTheClientReadWhenRecorded`, a plain test with no table.
  Its recorder half reaches the failed-body-read branch of `Recorder.RoundTrip` (`record.go:48`–`54`), which no other test reaches.
  It asserts the client's wrapped text at record time and the bare cause under a placeheld path.
  `TestRecorderAndReplay_BindTheTestsOwnValues` reaches the transport-failure branch (`record.go:43`–`46`).
  It pins the recorded wrapped text (line 190), the bare cause under `/x/{owner}/{number}/fail` (line 222), the replayed bound text (line 298), and a reading's error bound to the replay's API root (the `edit` reading).
  All of these assertions exist at the review base.
  Every recorded-failure behaviour the focus lists still has an asserting test.
  The diff adds no production code, so the only behaviour it adds is what these tests pin.
- **Name, doc comment and structure.**
  The name says a body read, matching its one case.
  The test has no doc comment, so no comment can disagree with it.
  The leftover table scaffolding is gone.
- **Summary wording.**
  `_lym/landing/summary.md` lines 24–25 describe the body-read test only, and that matches the test.
  The summary does not say that the existing `TestRecorderAndReplay_BindTheTestsOwnValues` already pins the replayed transport-failure text the Goal asks to cover.
  The incremental rule allows only BLOCKING findings, and this gap is not BLOCKING, so it is listed under Rejected.

## Rejected

- The body-read test's last assertion, `replay.Readings()[0].Err`, repeats the binding of a reading's error to the replay's API root, which `TestRecorderAndReplay_BindTheTestsOwnValues` pins through its `edit` reading. This is the same kind of duplicate F1 removed. It is NIT at most, which this incremental round cannot raise.
- The summary names the blast radius `testkit`, but the diff also changes `internal/loomcli/prreview_mail_integration_test.go`. That file is outside the changes file and below BLOCKING, so it is not raised.
- The `Loosened-Check:` trailers on bd5882838 name a subtest that did not exist at the review base, so the loosened-check rule does not apply and the trailers excuse nothing that needed excusing. They are harmless.

## Focus departures

- "In internal/testkit/ghrec/recordings_test.go, read TestReplay_FailsWithTheTextTheClientReadWhenRecorded …": that name no longer exists in the tree, because round 1's fix renamed the test. I judged the renamed `TestReplay_FailsABodyReadWithTheTextTheClientReadWhenRecorded` in its place.
