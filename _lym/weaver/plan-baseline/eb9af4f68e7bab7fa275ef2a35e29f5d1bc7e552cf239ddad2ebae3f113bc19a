# Card 21 — shed-flows

**Create:**
- `plan:internal/battenshed#TestInnerRunFlow_SpawnsRunsHaltsAwaitsAndEnds` -> `func TestInnerRunFlow_SpawnsRunsHaltsAwaitsAndEnds(t *testing.T)`
- `plan:internal/battenshed#TestInnerRunFailureFlow_SeamErrorsCancelsAndTheRespawnCap` -> `func TestInnerRunFailureFlow_SeamErrorsCancelsAndTheRespawnCap(t *testing.T)`
- `plan:internal/battenshed#TestNoticeFlow_StateChangesHandBacksAndHolds` -> `func TestNoticeFlow_StateChangesHandBacksAndHolds(t *testing.T)`
- `plan:internal/battenshed#TestWorktreeCreate_Outcomes` -> `func TestWorktreeCreate_Outcomes(t *testing.T)`
- `plan:internal/battenshed#TestWorktreeTeardown_Outcomes` -> `func TestWorktreeTeardown_Outcomes(t *testing.T)`
- `plan:internal/battenshed#TestLand_Outcomes` -> `func TestLand_Outcomes(t *testing.T)`
- `plan:internal/battenshed#TestSeedChild_Outcomes` -> `func TestSeedChild_Outcomes(t *testing.T)`

**Uses:**
- `internal/battenshed#newInnerRunDeps`
- `internal/battenshed#fakeClock`
- `internal/battenshed#statusResult`
- `internal/battenshed#newRespawnHarness`
- `internal/battenshed#newRestepHarness`
- `internal/battenshed#awaitingStatus`
- `internal/battenshed#pidMarker`
- `internal/battenshed#waitingPrimeLock`
- `internal/battenshed#fakeLay`
- `internal/battenshed#newNoticeHarness`
- `internal/battenshed#newLandFixture`
- `internal/battenshed#fakePrimeLock`
- `internal/battenshed#holdingCreate`
- `internal/battenshed#teardownCallRecorder`
- `internal/battenshed#recordingPrimeLock`
- `internal/battenshed#newSeedChildDeps`
- `internal/battenshed#NewWorktreeCreate`
- `internal/battenshed#NewWorktreeTeardown`
- `internal/battenshed#NewInnerRun`

**After:**
- `18-shed-innerrun-rules`
- `19-shed-producer-rules`
- `20-shed-rig`

**Intent:**
Add `internal/battenshed`'s broad flows over the inner run and its producers (D3), all `tier0`, over the rig of card 20.
Each asserts that reads, the decisions of cards 18 and 19, and actions wire together; none asserts a row's outcome again.

- `TestInnerRunFlow_SpawnsRunsHaltsAwaitsAndEnds` drives one `NewInnerRun` producer through `Call` over `newInnerRunDeps` and the fake clock, with the re-step seams `DriverStrand`, `ChildBuildChanged` and `HandBack` wired as `newRestepHarness` wires them, and the awaiting child built with `awaitingStatus` and `pidMarker`:
  it spawns until a spawn is confirmed, waits while the child runs, warns once on a halt and re-steps a changed binary, waits exempt while awaiting, resumes once on an approval, and finishes once the done child's driver exits.
  Each step asserts the spawns, the reported wait reason, the markers written and the outcome. It adds about 0.3 s to one `tier0` run.
- `TestInnerRunFailureFlow_SeamErrorsCancelsAndTheRespawnCap` drives the same producer through a failed spawn returned as an error and retried on the next call, a status read error returned as an error, a seam error logged once per episode, a cancel during a seam error reported as the cancel, and three respawns without progress stopping at the cap.
  It adds about 0.3 s.
- `TestNoticeFlow_StateChangesHandBacksAndHolds` drives `newNoticeHarness` through a state change noticed once, a hand-back notice, a live arbiter holding the state change through its stop hold, and a delivery retried within its caps. It adds about 0.3 s.
- `TestWorktreeCreate_Outcomes`, `TestWorktreeTeardown_Outcomes`, `TestLand_Outcomes` and `TestSeedChild_Outcomes` are one table each over their producer's outcomes through `Call`:
  create's lock taken only through its hold, an error stuck verbatim, a lock held past its bound, a cancel during the wait (`waitingPrimeLock`);
  teardown's order once the lock is free, a shutdown failure never removing, a false level ending done with the pair standing, a cancel before the call and during the lock wait;
  land's dispositions, a failing step stuck with one notice, the dirty-prime and deploy waits;
  seed-child's recipe from the board, an unreadable board stuck, a failed commit stuck, a failed push warning and done, the watched marker once committed (`fakeLay`).
  Each table holds the cases of its producer's per-case tests, which the package's cut card then deletes by the redundancy report, the new table being their covering test.
  A stuck case asserts its reason, way forward included. Together they add about 0.5 s.

The narrow tests these flows and tables cover go in the package's cut card, by the redundancy report.
`seamchild_linux_test.go`'s `TestSeedChild_AFailedRecordWriteKeepsTheFilesItMadeItsOwn` stays `tier1` (D4) and is not touched.
