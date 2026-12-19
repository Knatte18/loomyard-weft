# Card 13 — farm-serve-flow

**Edit:**
- `lymnet/farmserve_test#TestRun`

**Uses:**
- `lymnet/farmserve#Run`
- `lymnet/farmserve_test#pipeDial`
- `lymnet/farmserve_test#awaitHello`
- `lymnet/farmserve_test#caller`
- `lymnet/farmserve_test#options`
- `lymnet/farmserve_test#waitRecorder`

**After:**
- `8-farm-rig`
- `9-farm-update-rules`
- `10-farm-provision-rule`
- `11-farm-root-rules`

**Intent:**
Make `TestRun` `lymnet/farmserve`'s one `tier0` serve flow over a pipe dial (D4), in `serve_test.go`, which card 8 made a file of package `farmserve`.
It already drives `Run` over `pipeDial`, so it widens and no top-level test is added; the name is free to keep, since `pattern/PATTERN-run-fsm.md`'s `TestRun` is `internal/runpusher`'s (D5).

`TestRun` becomes a table of shapes of use; each row runs the server through `Run` over the rig's pipe dial, its `caller` speaking the frames a hub sends after `awaitHello`:
- admission: a kit peer of an approved origin is admitted and answered its share; a hub the policy keeps off is refused at its Provision with the kept-off cause, and is closed once the keep-off is removed;
- lease: a lease within the share is granted and runs; a lease that waited is answered by the policy as it then reads (granted, refused once dropped, requeued under a lowered cap);
- refusal: a lease of a farm that no longer holds it ends with no result;
- update: a caller of another build is refused runs; an update is taken while another is pending, the second caller refused and closed once the first ends; a broken update is given up; a draining farm refuses.
Each row asserts what the package sends or records: the frames the caller reads (queue reports, lease answers, refusal causes), the connection's close, and the update record.
It asserts no unexported field.
Its current cases stay as rows where no new row reaches their branch.

It folds the uncited overlapping callers of `serve_test.go`, `connection_test.go` and `update_test.go` (D4): card 16 deletes each one a row here covers.
The tests a `pattern/` background names stay beside it under their names, each trimmed in card 16 to the rule its background cites: `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub` (`pattern/PATTERN-gate-farm.md`), `TestACallerOfAnotherBuildIsGrantedNoRun` and `TestFarmReleaseRecords` (`pattern/PATTERN-lym-release.md`).
It drives the wiring of cards 9 to 11's functions into the connection, updater and scheduler.
It runs in about two seconds of one `tier0` run, its waits on `waitRecorder` rather than on the clock.

**ImpactSummary:** Test-only inside `lymnet/farmserve`: one existing test widens into the serve flow, name kept; no helper signature, production file or other module changes.
