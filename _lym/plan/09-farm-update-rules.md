# Card 9 — farm-update-rules

**Create:**
- `lymnet/farmserve/updaterules.go`
- `plan:lymnet/farmserve#updateBeginFacts` -> `type updateBeginFacts struct`
- `plan:lymnet/farmserve#updateBeginRefusal` -> `func updateBeginRefusal(f updateBeginFacts) (refusal string, blocked bool)`
- `plan:lymnet/farmserve#judgeFacts` -> `type judgeFacts struct`
- `plan:lymnet/farmserve#judgeAction` -> `type judgeAction int`
- `plan:lymnet/farmserve#judgeReport` -> `func judgeReport(f judgeFacts) judgeAction`
- `plan:lymnet/farmserve#keptOffFacts` -> `type keptOffFacts struct`
- `plan:lymnet/farmserve#keptOffEnded` -> `func keptOffEnded(f keptOffFacts) bool`

**Edit:**
- `lymnet/farmserve#updater.begin`
- `lymnet/farmserve#connection.judgeAgain`
- `lymnet/farmserve#connection.closeOnceKeptOffEnds`
- `lymnet/farmserve#TestBeginRefusesWhileTheFarmDrains`
- `lymnet/farmserve#TestACallerOfAnotherBuildIsGrantedNoRun`
- `lymnet/farmserve#TestBeginProvisionRefusesWhatItCannotMeet`

**Uses:**
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve#takenFromAnother`
- `lymnet/farmserve#drainRefusal`
- `lymnet/farmserve#updateRecord.refusal`
- `lymnet/farmserve#updateRecord.refuseRelease`

**After:**
- `8-farm-rig`

**Intent:**
Move the lease and update choice (D2) into pure functions in the new production file `lymnet/farmserve/updaterules.go`, in `lymnet/farmserve` and not `lymnet/farmcore`, which holds the hub side's decisions.

- `updateBeginFacts` holds whether the scheduler drains, the refusal the update record holds for the build, whether an update is pending, whether it is installed or shared, and its build.
  `updateBeginRefusal` returns the refusal in today's order: `drainRefusal`; the record's refusal of a build refused for good; for a pending update, the installed, shared or `takenFromAnother` refusal with `blocked` true, so the caller is closed once the pending update ends.
  It returns `""` when the farm may take the update.
  `updater.begin` reads in today's order under its lock: it fills the drain fact first and asks the function, reading the update record only when the farm does not drain, then asks again with the record's refusal and the pending state.
  So a draining farm reads no record, as today.
  It appends the connection to `blocked` when told, and keeps the temp-file creation, its retry-span close, the pending record and the scheduler hold at its site.
- `judgeFacts` holds whether the release take failed, the refusal it gave, whether the caller is refused for its key, and its mismatch refusal.
  `judgeReport` returns warn, close, refuse-for-key or offer, in `connection.judgeAgain`'s switch order; `judgeAgain` keeps its reads, the log line and each effect.
- `keptOffFacts` holds whether the Provision was refused for a kept-off row and the admission as just read.
  `keptOffEnded` reports whether that refusal ended: refused, and the admission is neither `AdmitRowKeptOff` nor `AdmitRowUnnamed`.
  `closeOnceKeptOffEnds` closes the connection when it reports true.
- The refused-build bound, `updateRecord.refuseRelease`, and the record's lookup, `updateRecord.refusal`, are already pure (D2's already-pure clause); `TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound` stays their table.
  `leaseSlots` and the scheduler's drain and update hold stay in `scheduler.go`, their rows in `TestScheduler`.

Each function's table joins the `tier0` test that already tests its rule (D2), as a subtest table over its fact struct with literal expectations, so no top-level test is added:
- `TestBeginRefusesWhileTheFarmDrains` takes the `updateBeginRefusal` rows: a draining farm, a build refused for good, an installed, a shared and a taken-from-another pending update, and a free farm; card 16 keeps it as the begin rule's table.
- `TestACallerOfAnotherBuildIsGrantedNoRun`, which `pattern/PATTERN-lym-release.md` cites for the mismatch refusal and the release offer, takes the `judgeReport` rows, one per branch; it keeps its name.
- `TestBeginProvisionRefusesWhatItCannotMeet`, whose subtest holds the kept-off refusal's end, takes the `keptOffEnded` rows, one per admission.
Their live-connection cases stay; card 16 judges them against these rows and card 13's serve flow.
The rows add under 0.1 seconds to one `tier0` run.

Bound: no moved function waits, sleeps, locks, spawns or assigns a deps field; the lock stays in `updater.begin`, and `connection.go`, a file `cmd/lym/daemonwakeups_test.go` lists, keeps its name.

**ImpactSummary:** Three production members of `lymnet/farmserve` call new pure functions with unchanged signatures and outcomes, and three existing `tier0` tests widen; one new production file, no other package changes.
