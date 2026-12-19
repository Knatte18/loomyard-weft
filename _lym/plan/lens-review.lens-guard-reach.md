```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: checked whether each guard, refusal or branch the cards add can be reached from a real entry point.

1. **MEDIUM, card 17 (`checkHoldRequest`, D2): the duration branch cannot be reached, or else D2 breaks.**
   - Today `Store.Hold` checks the duration before the target read: `internal/creelengine/verbs.go:1250-1252` runs before `s.strandTarget(receiver)` at `:1253`.
   - Moving the duration check after that read changes an outcome. A zero or too-long duration aimed at an unknown or unresolvable receiver would return the `strandTarget` error instead of `creel: a hold lasts at most %s`. So by the card's own condition the check stays first.
   - If it stays first, the duration branch inside `checkHoldRequest`, called after the read, can never fire from `Store.Hold`: every bad duration was already refused at `:1250`. Its `TestMailRules` rows then test a branch no entry point reaches.
   - The card also leaves this choice open ("only if that changes no outcome, and otherwise stays first"). That is a research step whose answer is already in the code.
   - Fix: keep the duration check in `Store.Hold` ahead of the read. Have `checkHoldRequest` take only `sender` and `target` and hold the two strand refusals (`:1257-1262`). Drop its duration parameter and rows.

2. **LOW, card 23 (`deliverDrops`): the signature cannot express the three outcomes the Intent gives it.**
   - The Intent's three outcomes are: drop with a notice, hold the cursor, and deliver when there is no error.
   - `func deliverDrops(err error) bool` returns false both for nil (deliver) and for a transport error (hold).
   - The hold-versus-deliver branch therefore stays inline in `bridgeReader.deliver`, as the `case err != nil` that follows `case creelengine.IsDaemonRefusal(err)` (bridgein.go 345-368, per the exploration). The "no error" row of `TestRetryRules` cannot tell deliver from hold.
   - Fix: either cut the rule to the daemon-refusal drop alone and drop the "none" row, or return a three-valued result.

Every other guard is reachable; no finding:
- card 2 `judgeHoldWrite`
- card 3 `owedEntryStands` and `syncStepProgressed`
- card 11 `judgeRunSettingsCaller`, including its sandbox-error, autonomy and parent-beam branches
- card 12 `splitStrandListing` and `closeRefusal`
- card 15 `judgeTentedSend`, `judgeSlackBudget` and `judgeSenderTented`
- card 16 `deliveryAction`
- card 23 `failingWindow`, `refusalDrops` and `pastMachineRetention`
- card 24 `relayLockWait`, `firstReadOutcome` and `forwardedToEnsure` (a `slugOf` error is a failure today, relay.go:410-414)
- the skip rows of cards 6 and 7
- the hook seam of card 6

Calls made:
- `sed -n 1225,1280p internal/creelengine/verbs.go`: `Store.Hold`'s check order, which my context lacked; the exploration gave only its span.
