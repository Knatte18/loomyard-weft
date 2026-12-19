# Card 20 — shed-rig

**Create:**
- `internal/battenshed/rig_test.go`

**Move:**
- `internal/battenshed#fakeClock`
- `internal/battenshed#producerFunc`
- `internal/battenshed#passDriver`
- `internal/battenshed#freshPerCall`
- `internal/battenshed#newInnerRunDeps`
- `internal/battenshed#statusResult`
- `internal/battenshed#pidMarker`
- `internal/battenshed#testGrace`
- `internal/battenshed#maxFakeSleeps`
- `internal/battenshed#awaitingStatus`
- `internal/battenshed#doneStatus`
- `internal/battenshed#haltedStatus`
- `internal/battenshed#newRunShed`
- `internal/battenshed#restepHarness`
- `internal/battenshed#newRestepHarness`
- `internal/battenshed#lockHarness`
- `internal/battenshed#newLockHarness`
- `internal/battenshed#respawnHarness`
- `internal/battenshed#newRespawnHarness`
- `internal/battenshed#noticeHarness`
- `internal/battenshed#newNoticeHarness`
- `internal/battenshed#parked`
- `internal/battenshed#landFixture`
- `internal/battenshed#newLandFixture`
- `internal/battenshed#frictionFixture`
- `internal/battenshed#newFrictionFixture`
- `internal/battenshed#fakePrimeLock`
- `internal/battenshed#waitingPrimeLock`
- `internal/battenshed#holdingCreate`
- `internal/battenshed#readStuckFile`
- `internal/battenshed#teardownCallRecorder`
- `internal/battenshed#recordingPrimeLock`
- `internal/battenshed#seedChildCalls`
- `internal/battenshed#withNoRunSettings`
- `internal/battenshed#newSeedChildDeps`
- `internal/battenshed#fakeLay`

**Intent:**
Gather `internal/battenshed`'s test support into one rig (D2).

`internal/battenshed/rig_test.go` is a new support-only file, `untagged`, in `package battenshed`: it holds no test function, so it carries no `tiergate.Require` line.
Every harness, fake and fixture above moves into it unchanged from the file that declares it today (`innerrun_test.go`, `innerrun_awaiting_test.go`, `innerrun_halted_test.go`, `innerrun_parentlock_test.go`, `innerrun_respawncap_test.go`, `notice_test.go`, `land_test.go`, `landfriction_test.go`, `create_test.go`, `teardown_test.go`, `seamchild_test.go`), with the methods declared on each and the small helpers each calls.
A moved member keeps its name, so every caller keeps compiling, `seamchild_linux_test.go`'s use of `newSeedChildDeps` and `fakeLay` included.
`testmain_test.go` stays as it is: its `fsizekit.ServeChild` branch serves the child of the `tier1` test of `seamchild_linux_test.go`.

The moved support already passes `TestToldGeometryInvariant_AllowlistOnly`'s import scan in its old files, so the rig imports nothing outside `battenshedAllowedImports`.
No stand-in kind is new (D8).
The package's cut card folds the per-file harness types its remaining flows share into options of one harness.
No test changes behaviour, so the card adds nothing to a `tier0` run.
