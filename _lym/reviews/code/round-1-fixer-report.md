---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence says every wake restarts the time, which the F1 and F2 fixes made false. The comments now add that a standing refused push, or twice the value spent awake, ends that."
  - id: F7
    disposition: fixed
---

## Changes

- F1, F2: the wake no longer holds the push summary while a refused push stands,
  or once the owed period has had two thresholds of awake time.
  `owedLine` in `internal/dobbyengine/pushsummary.go` now also reports a refusal.
  The comments, `internal/dobbyengine/doc.go` and `internal/fabricengine/template.yaml` say both limits.
  Red-checked: `TestPushSummary/ARefusedTargetBlocksTheAllClearUntilItsEntryIsDropped`
  failed with the refusal exemption removed, with no notice at the 10 minute tick.
  The two-threshold bound of F2 has no test.
- F3: `answeredQuestionOf` in `internal/relayengine/wait.go` counts a question still being handed on,
  so its held-turn notice is batched.
  No test covers the retried hand-on.
- F4: `pauserecord.WokeWithin` ignores a sleep that ends after `now`. No test covers this.
- F5: the warnings of `pushTimingOf` no longer speak for the pusher,
  and the comment of `wokeRecently` says what an unreadable threshold counts as.
- F6: comments on `PushNoticeAfterKey` and `PushTiming.NoticeAfter`.
- F7: comment on `State.Sleeps`.
- From the self-check: the `config.go` and `PushSummaryDeps.Threshold` comments name both limits,
  and `internal/relayengine/mailbox.go` and `docs/overview.md` name the handed-on case.

The last gate calls passed.
One earlier call failed when `go vet` crashed with SIGSEGV on the farm machine while compiling `internal/ideengine`,
which this round did not change; the same call passed on the next run.
`gofmt -l internal/` also lists `internal/beamcli/dobbyintake_integration_test.go`, which this round did not touch.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `config.go` comments omit both limits: fixed.
- fix-code-consistency, LOW, `PushSummaryDeps.Threshold` omits the two-threshold bound: fixed.
- fix-code-consistency, LOW, `mailbox.go` comment omits the handed-on case: fixed.
- fix-code-consistency, LOW, `docs/overview.md` omits the handed-on case: fixed.
- fix-proposal, LOW, the F6 and `Threshold` comments leave out the F1 and F2 limits: fixed, merged with the first two above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
