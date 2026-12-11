```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code changes (`placementChecked`, `resolve`, the reworded `checkTentedPlacement` messages, the new `TestDaemon_TentedSenderMail` row) for correctness.

1. **LOW (possible MEDIUM)** — `server.go` `placementChecked`: it now refuses a pane-resident program or EXTERNAL sender that was judged untented, when the hub switch is on and no record binds the pane.
   - Concrete input: an orch strand's pane, hub `tenting` on, the orch launched untented before records were kept, and a program claim `ly:LOOM`.
   - Step by step: `resolveSender` returns a program sender, and `senderTented` finds the pane and `StrandTented(orch)` = false, so the sender is untented. `placementChecked` then returns true (`Kind != KindStrand`, `HubTenting` on). `PlacedPanes` has no record for that pane, so `names` is empty and `stated` = orch. `checkTentedPlacement` takes the `len(names) == 0` branch and refuses with "no strand identity record binds that pane".
   - Before the fix this sender passed, and the change description's "limit to tented senders keeps unrecorded untented strands posting" no longer holds for it.
   - Whether orch strands get identity records is not shown in my context (I did not read it). The same refusal also now covers a strand-pane program sender whose launch record is untented, which is the `AProgramClaimFromATentedOrchsPane…` family of rows with `hubOn: false`. Those rows pass only because the switch is off.
   - Suggested bound: apply the untented-sender path only when `senderTented` found no pane (`pane == nil`). Otherwise the pane's own launch record already decides.

2. No findings on the rest:
   - **Test row:** `GuardsTheGoal_AProgramClaimFromAPaneReedsStateNoLongerListsIsRefused` runs correctly. `pane` is "" so `placedAs(alpha)` stays, no strand holds `os.Getpid()`, and `names` = [alpha] with `stated` = "" gives the asserted refusal. The fixer's red-check showed it failing with `placementChecked` broken.
   - **Existing no-pane row:** `AProgramSenderInNoPaneOutsideEveryTentIsDelivered` still passes, since `placed` is nil and both sides are empty.
   - **Messages:** the reworded `checkTentedPlacement` messages keep every fragment `identity_test.go` and `tenting_test.go` assert.
   - **Error path:** a `PlacedPanes` error is refused for the new untented path as for the tented one, and `HubTenting` being called twice is harmless.

Further tool calls: none, since my context held every file I needed.
