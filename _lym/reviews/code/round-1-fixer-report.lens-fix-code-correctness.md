```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's code changes (fix-code-correctness lens).

no findings

- F1, receive side: the subtest renamed `AReplyOfThePinnedAppIsDeliveredOnceWithItsReplyToAndDeliveredToAndARereadDeliversNothingNew` now posts a literal envelope `id=7 reply-to=3 delivered-to=ly:orch-2`. It asserts the whole `MachineMail`, including `ReplyTo: 3` and `DeliveredTo: "ly:orch-2"`. It passed in the gate. With `DeliveredTo: envelope.DeliveredTo` removed from `bridgein.go` `deliver`, it failed at `bridgein_test.go:261` (`DeliveredTo: ""`). The reread and cursor assertions are unchanged. No helper signature changed (`bridgeText` and `peerSays` are untouched), so no caller can break.
- F1, send side: `other` now carries `ReplyTo: 4, DeliveredTo: primeOrch`. The expected text is a literal format string `... id=2 reply-to=4 delivered-to=%s\nx` filled with `primeOrch`, not a call to `FormatBridgeMessage`. It passed in the gate. With `DeliveredTo: message.DeliveredTo` removed from `bridgeout.go` `sendOne`, it failed at `bridgeout_test.go:240`. The `button-off` report and no-notice assertions are unchanged.
- F6: only the doc comment changed. `ParseBridgeMessage` behaviour is unchanged, and the new sentence matches the parser, which accepts `tented=1` after `delivered-to` per the `bridgemessage_test.go` round trip.
- Restore: `git diff --stat` after the restore listed only the two test files and `bridgemessage.go`, so the break was fully undone before the commits.

Further tool calls made: none. My context already held the diff, the gate output with the defect in place, and the green run.
Throwaway repositories created: none.
