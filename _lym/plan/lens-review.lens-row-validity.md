```yaml
lens: row-validity
outcome: reported
```

Row-validity review of the eight-card release plan: can each planned test row reach the branch it claims, would it fail if the code were wrong, and is it needed.

**Findings**

1. **BLOCKING** — Card 5, step 5 of `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn`: the assertion that the down reason names the refusal fails, because the farm's own offer clears it.
   - Card 2's `hub.report` step 4 sets `ReleaseDown` to the refusal.
   - Card 5's `takeReleaseHeld` then offers R1 (serial 10) to the signer's listener, which holds serial 20, because the serials differ.
   - The listener's `hub.offer` runs `lymrelease.Decide`. Trust is `Own`, so the verdict is `DecisionNone`, and the listener calls `h.setReleaseDown(held, standingReleaseCause(...))` (`internal/farmlisten/release.go:99-101`).
   - `standingReleaseCause` returns "" for a production machine with no local refused record (`internal/farmlisten/release.go:34-55`). That clears the refusal down reason.
   - The same clearing hits any listener that holds a farm-refused serial and is offered the running release. D4 says the down reason names the refusal and its cause, so the plan ships a wrong behavior.
   - Neither card 2 nor card 5 stops the offer, or the `DecisionNone` path, from overwriting a farm-sourced `ReleaseDown`.

2. **MEDIUM** — Card 3 `TestFarmReleaseRecords` and card 4's new rows in `TestACallerOfAnotherBuildIsGrantedNoRun`: the hand-built receivers carry no release store, and no card says what a nil store means.
   - `connectionOn` builds `&dialer{opts, hub, machine}` with `updates` nil (`internal/farmserve/connection_test.go:65-71`).
   - `TestACallerOfAnotherBuildIsGrantedNoRun` hand-builds `&updater{opts, sched}` with no store (`internal/farmserve/update_test.go:131-134`).
   - Card 3 puts the store on `updater` ("`updater` holds the store, which `serveStored` makes"). So `takeReleaseHeld`, `takeRepin` and `takeReleasePush` dereference a nil updater or store.
   - Neither card states the meaning of a nil store, or that these rows wire one (for example `updaterIn` plus `newReleaseStore` with `BuildID` set to the release's `LymSHA256`).

3. **MEDIUM** — Card 3 `TestFarmReleaseRecords` row "...and the next Hello names it", and the repin row's "next Hello names no running release": `connection.control` never builds a Hello.
   - Only `dialer.serve` builds it (`internal/farmserve/dial.go:194-201`), and these rows drive `connection.control` over `callerPair`.
   - The row has to call `releaseStore.hello` directly, and the card does not say so.
   - The repin row's "closes the connection" needs `closedBy` (`internal/farmserve/update_test.go:43`), which is not under Uses.

4. **MEDIUM** — Card 2 `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` push rows cannot read the push with the listed helper.
   - `receiveBinary` fails unless the first frame after the candidates is `FrameUpdateRequest` and every later one is `FrameUpdateChunk` (`internal/farmlisten/update_test.go:48-63`).
   - A push is `FrameReleaseHeld`, then `FrameReleasePush`, then `FrameReleasePushChunk`s, then `FrameUpdateChunk`s with no `UpdateRequest`.
   - The rows "ReleaseHeld ... then a push whose plugin and lym bytes equal" and "a Repin ... ahead of the ReleaseHeld" need a new reader helper, which the card does not list.

5. **MEDIUM** — Card 5 step 3: the second receiver installs nothing unless its installed-plugins record names the plugin, and the row does not say it does.
   - `Holds` counts a plugin the record does not name as matching (`internal/lymrelease/holds.go:630-634`), and `mirrorPlugin` skips it (`internal/lymrelease/install.go:908-912`).
   - With `lym` equal to R1's and no `RecordPlugin`, `Decide` returns `DecisionCurrent`. Nothing is written, so "its plugin cache matches and its release record is R1's" fails.
   - The row needs `RecordPlugin` for that receiver.

6. **MEDIUM** — Card 7's new `TestSocket_TentedPeer` row: "the held farm receives no `Repin`" can never fail.
   - Both listeners in that test are started by `startOnFreePort` with no farm dialing them (`internal/farmlisten/tentpeer_linux_test.go:152-163`), so no farm is held.
   - The table's `wantRefusal` is defined as "what the lease answer's refusal names" (line 168). A repin answer is no lease answer, so the row needs a new answer shape, which the card does not state.

7. **MEDIUM** — Card 3: no row reaches `restorePrevious` with a stored release and no previous binary.
   - In that case D4 records the release's build and serial and drops the stored release before the start exits. A miss there corrupts the farm's release state.
   - `TestRestorePreviousWithNoPreviousBinaryRestoresNothing` (`internal/farmserve/update_test.go:318`) stores no release, and the card keeps it unchanged.
   - Card 4's `TestUpdate` subtest covers only the case with a previous binary.
   - Making this a row of the existing test is the economical fix.

8. **MEDIUM** — Card 6: no row reaches the `unrecorded` path, where the installed release fails, no previous server exists, and the fetched hub build runs `refuse-release` before `install_fetched`.
   - It guards against re-running a failed release and against a lost refusal record (D4). `TestStartScript`'s three new subtests cover the previous-server fallback and the refused-build stop only.

9. **LOW** — Card 1: `RefuseReleaseMode` is declared "frozen as the other modes a start script relies on", but `TestDecodePairing`'s `StartScriptContract` subtest (`internal/farmwire/pairing_test.go:136-142`) is not extended to pin it. The card names only the field-name and frame-number rows.

10. **LOW** — Card 2's new `TestUpdate` subtest `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` needs a listener with no release. The same card makes `startUpdatingFarm` and `joinHub` give every listener a release, and does not say how a caller opts out.

11. **LOW** — Test economy, card 4 against card 5: after card 4, `TestUpdate`'s probe-refusal subtests check that the update record holds the refused release's build and serial. Card 5 step 5 asserts the same through a real farm, so one of the two repeats the other. The broad test could drop its record check and keep only the "no second push" check, which nothing else reaches.

12. **LOW** — Card 5's Uses omit `internal/testkit/lymbin#BuildWithLDFlags`, `internal/testkit/lymbin#StartFarm` and `internal/farmserve#updateRequestBody`/`closedBy`-style helpers that its Intent names or needs. Card 3's Uses omit `internal/farmserve#updaterIn` and `closedBy`.

**Tool calls**
- Grep for test functions and fakes in `farmserve`/`farmlisten`/`farmwire`: their locations and tiers were not in context.
- Read `callerPair`, `connectionOn`, `receiveEach`, `updaterIn` and the update tests in `farmserve/connection_test.go` and `update_test.go`: their bodies were not in context.
- Grep for `requestUpdate` and update-request users in tests, plus `TestDecodePairing`'s head and `greetAs`/`receiveBinary`: their bodies were not in context.
- Read `TestSocket_TentedPeer`'s table and `TestDecodePairing`'s contract and frame rows: not in context.
