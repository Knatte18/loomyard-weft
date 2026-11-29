# Card 5 — takeover-write-rule

**Create:**
- `plan:internal/fabriccore#TakeoverPushStep` -> `type TakeoverPushStep struct`
- `plan:internal/fabriccore#NextTakeoverPush` -> `func NextTakeoverPush(attempt int, delays []time.Duration, failed, rejected bool) TakeoverPushStep`
- `plan:internal/fabriccore#TakeoverLockRefusal` -> `func TakeoverLockRefusal(pair, run string) string`
- `plan:internal/fabriccore_test#TestNextTakeoverPush` -> `func TestNextTakeoverPush(t *testing.T)`
- `plan:internal/fabriccore_test#TestTakeoverLockRefusal` -> `func TestTakeoverLockRefusal(t *testing.T)`

**Edit:**
- `internal/fabricengine#takeoverBranch.land`
- `internal/fabricengine#TakeOverRun`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#takeoverBranch.rewriteOverOrigin`
- `internal/fabricengine#takeoverBranch.dropEntry`

**Intent:** Move the retry decision of the takeover entry's push and the wording of its held-lock refusal into `internal/fabriccore`'s `takeover.go` (D3).

`NextTakeoverPush` answers one push attempt from its number, counted from one, the delays, whether the push failed, and whether its error is a rejection.
A done push ends the loop.
A failure that is no rejection gives up with today's text: "push the takeover entry of run %q from %s".
A rejection past the last delay gives up with the "origin kept moving through %d attempts" text.
Any other rejection waits the attempt's delay and retries.
`TakeoverPushStep` carries whether to stop, the delay and the error text's form.
The engine fills in the run and the worktree, so every string stays byte for byte (D5).
`takeoverBranch.land` keeps the push lock, the before-push hook, the namespace read, the entry commit and `rewriteOverOrigin`.
It reads the rejection fact as today, `errors.Is(pushErr, gitrepo.ErrPushRejected)`, and asks `NextTakeoverPush`.
It does not use `outcomeClassOf`'s ranked class, which puts a protected-branch, takeover, anchor or auth class ahead of a rejection the error also wraps; such a rejection is retried today, and stays retried.
It sleeps the delay through `time.Sleep` as today, and on a stop joins the engine error, which wraps the push error, with `dropEntry`'s result as today, so `errors.Is` of `gitrepo.ErrPushRejected` still holds.
No loop runs more rounds than today.
`TakeOverRun` words its held teardown lock with `TakeoverLockRefusal` and keeps wrapping `ErrPairPushRunning`; its order of locks, fetches, archives, writes and fast-forwards stays in the engine.

Tests, `internal/fabriccore`'s `takeover_test.go`, tier0, about 0.05 seconds added to one tier0 run:
- `TestNextTakeoverPush` has rows for a done push, a failure that is no rejection, a rejection with delays left, a rejection past the last delay, and a rejection with empty delays.
- `TestTakeoverLockRefusal` pins the held-lock refusal's text for a pair and for the prime's `root`.
- `internal/fabricengine`'s `TestTakeOverRun` rows for the retry, the exhausted retry and the held lock stay as the git effects of each answer: the replay, the dropped entry and the untouched tips.
  Its exhausted-retry row's origin rejects as a plain non-fast-forward; the engine's rejection read is the one `land` makes today, so no row is added for a protected-branch text.

**ImpactSummary:** Two engine members of `takeoverwrite.go` now ask the core; `TakeOverRun`'s signature, errors and texts stay, and its one caller in `adoptcli` is unaffected.
