# Card 7 — dobby-rig

**Create:**
- `internal/dobbyengine/rig_test.go`
- `plan:internal/dobbyengine#rig` -> `type rig struct`
- `plan:internal/dobbyengine#rigOption` -> `type rigOption func(*rig)`
- `plan:internal/dobbyengine#newRig` -> `func newRig(t *testing.T, runs []RunView, opts ...rigOption) *rig`
- `plan:internal/dobbyengine#withKnockOffs` -> `func withKnockOffs() rigOption`
- `plan:internal/dobbyengine#withNotices` -> `func withNotices() rigOption`
- `plan:internal/dobbyengine#withReminders` -> `func withReminders() rigOption`
- `plan:internal/dobbyengine#withDailyJobs` -> `func withDailyJobs() rigOption`
- `plan:internal/dobbyengine#withIntake` -> `func withIntake(level AutonomyLevel) rigOption`

**Move:**
- `internal/dobbyengine#passHarness`
- `internal/dobbyengine#newPassHarness`
- `internal/dobbyengine#passFake`
- `internal/dobbyengine#loopHarness`
- `internal/dobbyengine#newLoopHarness`
- `internal/dobbyengine#loopHarness.run`
- `internal/dobbyengine#loopClock`
- `internal/dobbyengine#newLoopClock`
- `internal/dobbyengine#loopLogCall`
- `internal/dobbyengine#failNext`
- `internal/dobbyengine#fakeCatchUpDeps`
- `internal/dobbyengine#handOverRun`
- `internal/dobbyengine#goneRig`
- `internal/dobbyengine#newGoneRig`
- `internal/dobbyengine#knockOffFake`
- `internal/dobbyengine#newKnockOffHarness`
- `internal/dobbyengine#noticeFake`
- `internal/dobbyengine#newNoticeHarness`
- `internal/dobbyengine#stallFake`
- `internal/dobbyengine#newStallHarness`
- `internal/dobbyengine#wirePiecer`
- `internal/dobbyengine#haltAt`
- `internal/dobbyengine#reminderFake`
- `internal/dobbyengine#newReminderHarness`
- `internal/dobbyengine#newIntakeHarness`
- `internal/dobbyengine#newTriageAgentHarness`
- `internal/dobbyengine#triageAgentFake`
- `internal/dobbyengine#newTidyHarness`
- `internal/dobbyengine#tidyShuttleFake`
- `internal/dobbyengine#teardownFake`
- `internal/dobbyengine#holdLoopLock`
- `internal/dobbyengine#writeLoopRecord`
- `internal/dobbyengine#intakeHarness`
- `internal/dobbyengine#tidyHarness`
- `internal/dobbyengine#piecerFake`
- `internal/dobbyengine#piecerShuttleFake`
- `internal/dobbyengine#triageAgentShuttleFake`
- `internal/dobbyengine#archiveTagExpiryHarness`
- `internal/dobbyengine#newArchiveTagExpiryHarness`
- `internal/dobbyengine#boltSquashHarness`
- `internal/dobbyengine#newBoltSquashHarness`
- `internal/dobbyengine#cacheTrimHarness`
- `internal/dobbyengine#newCacheTrimHarness`

**Uses:**
- `internal/dobbyengine/doc.go`

**Intent:**
Gather `internal/dobbyengine`'s shared test support into one rig (D2).

`internal/dobbyengine/rig_test.go` is a new support-only file, `untagged`: it holds no test function, so it carries no `tiergate.Require` line, and it stays in `package dobbyengine`.
The moved members go into it unchanged, each from the file that declares it today (`passes_test.go`, `loop_test.go`, `loop_catchup_test.go`, `loop_worktreegone_test.go`, `knockoff_test.go`, `runnotice_test.go`, `runstall_test.go`, `piecer_test.go`, `waitreminder_test.go`, `intake_test.go`, `triageagent_test.go`, `tidy_test.go`, `leftover_test.go`, `archivetagexpiry_test.go`, `boltsquash_test.go`, `cachetrim_test.go`).
Every method declared on a moved type moves with it, the methods other files add to `passHarness` included (`tick`, `failingTick`, `state`, `probeAfter`, `listAs`, `tickAt`, `advance`, `restartDobby`, `runNotices`, `minutes`, `tickAfter`),
and so does each small helper only a moved constructor or method calls, such as the runstall helpers `chaseKeys`, `firstChaseLines` and `requireChases`.
A member moved here keeps its name, so every caller keeps compiling.

The rig adds `newRig`, one pass harness over `newPassHarness` whose options wire the seams a flow family needs, built from the fakes above and from the daily-job harnesses' seam fakes:
`withKnockOffs` (the knock-off, stall and piecer fakes), `withNotices` (the run-notice fake), `withReminders` (the reminder fake), `withDailyJobs` (the archive tag expiry, Bolt squash, cache trim, leftover teardown and done-run seams) and `withIntake` (the intake and triage agent fakes at a level).
`rig` holds the harness and each wired fake, so a flow asserts what each seam received.
A nil option field of `rig` means that family is not wired, and its seams stay as `newPassHarness` leaves them.
No kind of stand-in is new (D8): every option wires a fake a test of the package already uses.

`dobbyengine`'s `export_test.go` stays the rig's export to the external test package, and `internal/dobbyengine_test#quietCreel` stays in `knockoff_relay_test.go` (D2).
The per-file harness types that are left once the cut deletes their tests are folded into `newRig` options by the package's cut card.
No test changes behaviour, so the card adds nothing to a `tier0` run.
