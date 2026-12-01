# Record a usage-limited turn end so gatefixer tests drop their claudeengine stand-ins

`usage-limit-recording` · Note · enhancement, claude, gate, testkit

Depends on: [`usage-limit-wait`](design-usage-limit-wait.md)

## Seen (2026-12-01)

`usage-limit-wait` added two stand-ins in `internal/testkit/shuttlefake/usagelimit.go`, `UsageLimitEngine` and `UsageLimitSignalEngine`.
They answer for claudeengine's usage-limit reading, activity reading, session signals and account switch with hand-written answers,
and gatefixer's usage-limit `TestAwait` rows run on them.
claudeengine's corpus holds no recording of a usage-limited turn end, so those rows cannot drive the real engine,
and Code-Review round 2 (finding F14) offered to keep the stand-ins under a Pattern-Departure from `PATTERN-test-stand-ins`.
Remove this note if the run's landing deleted `usagelimit.go` instead.

## Idea

Record a usage-limited turn end with its transcript as a claudeengine corpus case through a `tier3` contract test.
Then drive gatefixer's usage-limit `TestAwait` rows through the real `claudeengine.Claude` over that recording,
with an account file whose fixed row makes `SwitchAccount` answer false, and delete `usagelimit.go`.
Whether a `claudeengine.Claude` can be built from gatefixer's tests that way is unverified.
