# Card 12 — farm-serve-flow

**Edit:**
- `lymnet/farmserve#TestRun`

**Uses:**
- `lymnet/farmserve#Run`
- `lymnet/farmserve#pipeDial`
- `lymnet/farmserve#awaitHello`
- `lymnet/farmserve#caller`
- `lymnet/farmserve#options`
- `lymnet/farmserve#waitRecorder`

**After:**
- `7-farm-rig`
- `8-farm-update-rules`
- `9-farm-provision-rule`
- `10-farm-root-rules`

**Intent:**
Make `TestRun` `lymnet/farmserve`'s one `tier0` serve flow over a pipe dial (D4), in `serve_test.go`, which card 7 made a file of package `farmserve`.
It already drives `Run` over `pipeDial`, so it widens and no top-level test is added; the name is free to keep, since `pattern/PATTERN-run-fsm.md`'s `TestRun` is `internal/runpusher`'s (D5).

`TestRun` becomes a table of shapes of use; each row runs the server through `Run` over the rig's pipe dial, its `caller` speaking the frames a hub sends after `awaitHello`:
- admission: a kit peer of an approved origin is admitted and answered its share; a hub the policy keeps off is refused at its Provision with the kept-off cause, and is closed once the keep-off is removed;
- lease: a lease within the share is granted and runs; a lease that waited is answered by the policy as it then reads (granted, refused once dropped, requeued under a lowered cap);
- refusal: a lease of a farm that no longer holds it ends with no result;
- update: a caller of another build is refused runs; an update is taken while another is pending, the second caller refused and closed once the first ends; a broken update is given up; a draining farm refuses.
Each row asserts what the package sends or records: the frames the caller reads (queue reports, lease answers, refusal causes), the connection's close, and the update record.
It asserts no unexported field.
Its current cases stay as rows where no new row reaches their branch.

It folds the uncited overlapping callers of `serve_test.go`, `connection_test.go` and `update_test.go` (D4): card 15 deletes each one a row here covers.
The tests a `pattern/` background names stay beside it under their names, each trimmed in card 15 to the rule its background cites: `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub` (`pattern/PATTERN-gate-farm.md`), `TestACallerOfAnotherBuildIsGrantedNoRun` and `TestFarmReleaseRecords` (`pattern/PATTERN-lym-release.md`).
It drives the wiring of cards 8 to 10's functions into the connection, updater and scheduler.
It runs in about two seconds of one `tier0` run, its waits on `waitRecorder` rather than on the clock.

**ImpactSummary:** Test-only inside `lymnet/farmserve`: one existing test widens into the serve flow, name kept; no helper signature, production file or other module changes.
