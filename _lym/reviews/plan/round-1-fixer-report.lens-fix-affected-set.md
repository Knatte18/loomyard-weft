```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that each set-shaped finding's fix covers every member.

**Findings left unchecked:** none. I checked the sets behind F2, F4, F5, F8, F11 and F16. F6 and F10 I checked from context.

1. **MEDIUM. Card 4, `TestUpdate` bullets (F4's set): two more listener-state waits break, and no card says to change them.**
   - **Refused start.** In `AnUpdatedServerWhoseStartProbesFailPutsThePreviousBack…`, `update_integration_linux_test.go:404` waits for `farmOf(built, "its start probes failed once it was put in place")`, which reads `Farms[0].Down`.
     - Under card 4 the restored farm's Hello names serial 2 refused.
     - The listener then pushes nothing (card 2, step 4) and puts the cause in `ReleaseDown` through `setReleaseDown`, with `BuildDown` set by step 6.
     - No `UpdateRequest` is sent, so the farm refuses nothing and `Down` stays empty. The wait times out.
     - Card 4's bullet for this subtest covers only the restored release record and the update record.
     - The wait has to read `ReleaseDown` or `DownReason`.
   - **Pending push.** `ACallerOfAnotherBuild…`, `:291`, waits for `second` to show `Down` containing `takes this hub's build once its active runs end`.
     - Under card 4 `second` pushes a release.
     - Card 2 step 3 words that `markDown` cause as the farm "taking this machine's release of that serial once its active runs end", so the substring no longer matches.
     - The F4 bullet replaces only the `checkInstalled` call.

2. **LOW. Card 2, the list of doc comments to change (F11's set): one member is missing.**
   `internal/farmlisten/update.go:1` is the file comment "update.go sends a held farm this hub's farm server binary when the farm runs another build."
   Cards 2 and 4 make that false, and the comment is on no card's list. Card 2 names only `hub.provision`'s comment, `Options.FarmBinary`'s and the `runFarmListen` warning.

The other sets are covered:
- **F2:** `TestAnUpdateThatArrivesBrokenIsGivenUp` and the other `u.begin` tests give up, or are refused, for their own causes, so they still hold.
- **F5:** `joinHub`'s only callers are `TestUpdate` and card 5.
- **F8:** the only listener test that sets `FarmBinary` is the one card 2 deletes.
- **F16:** every created or widened tier0 test carries an estimate, card 7's included.

Calls made (no throwaway repositories created):
- Read `internal/farmserve/update_test.go` from line 100: the context held only its helper `updaterIn`.
- Grepped non-test comments for the old update and fetch wording: F11's search was not in context.
- Grepped users of the update-path symbols across `internal`, `cmd` and `tools`: callers outside `farmserve` were not in context.
- Grepped cards 7 and 8 for tier0 estimates, and Go sources for the old down-cause wording: neither was in context.
