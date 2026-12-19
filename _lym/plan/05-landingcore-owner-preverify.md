# Card 5 — landingcore-owner-preverify

**Create:**
- `internal/landingcore/owner.go`
- `internal/landingcore/owner_test.go`
- `plan:internal/landingcore#OwnerFacts` -> `type OwnerFacts struct`
- `plan:internal/landingcore#OwnerAnswer` -> `type OwnerAnswer struct`
- `plan:internal/landingcore#OwnerCheck` -> `func OwnerCheck(f OwnerFacts) OwnerAnswer`
- `plan:internal/landingcore#LockRecheckFacts` -> `type LockRecheckFacts struct`
- `plan:internal/landingcore#LockRecheck` -> `func LockRecheck(f LockRecheckFacts) Stop`
- `plan:internal/landingcore#PreVerifyFacts` -> `type PreVerifyFacts struct`
- `plan:internal/landingcore#PreVerifyStep` -> `type PreVerifyStep int`
- `plan:internal/landingcore#NextPreVerifyStep` -> `func NextPreVerifyStep(f PreVerifyFacts) PreVerifyStep`
- `plan:internal/landingcore#HandOffFacts` -> `type HandOffFacts struct`
- `plan:internal/landingcore#HandOffStep` -> `type HandOffStep int`
- `plan:internal/landingcore#HandOffSteps` -> `func HandOffSteps(f HandOffFacts) []HandOffStep`
- `plan:internal/landingcore_test#TestOwnerCheck` -> `func TestOwnerCheck(t *testing.T)`
- `plan:internal/landingcore_test#TestLockRecheck` -> `func TestLockRecheck(t *testing.T)`
- `plan:internal/landingcore_test#TestNextPreVerifyStep` -> `func TestNextPreVerifyStep(t *testing.T)`
- `plan:internal/landingcore_test#TestHandOffSteps` -> `func TestHandOffSteps(t *testing.T)`

**Edit:**
- `internal/landingshed#Finalize.ownerChecks`
- `internal/landingshed#ownerHaltReason`
- `internal/landingshed#Finalize.handedOverStop`
- `internal/landingshed#Finalize.handOver`
- `internal/landingshed#Finalize.recheckLock`
- `internal/landingshed#parentGuard.stillHeld`
- `internal/landingshed#Finalize.preVerify`
- `internal/landingshed#Finalize.landedWhilePreVerifying`
- `internal/landingshed#Finalize.otherLockHolder`
- `internal/landingshed#Finalize.preVerifyTip`
- `internal/landingshed#Finalize.preVerifiedStands`
- `internal/landingshed#Finalize.preVerifiedAtTaskHead`
- `internal/landingshed#Finalize.checkGate`
- `internal/landingshed#Finalize.pushParent`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `internal/landingcore/doc.go`

**Uses:**
- `internal/landingshed/doc.go`
- `internal/landingshed#decideHandOff`

**After:**
- `2-landingcore-finalize-steps`

**Intent:**
Move the owner, recheck, pre-verify and hand-off choices (D2's fourth bullet) into `internal/landingcore`.

- `OwnerCheck` holds `ownerChecks`, `ownerHaltReason`, `handedOverStop` and `handOver`:
  held goes to the reconcile verdict alone; unreachable origin is transient; the run owner is the first entry owned elsewhere and, with a hand-over seam, the run hands over with its subject falling back to the slug;
  parent ownership defaults to here; no run owner and a parent here go on; otherwise the halt with `ownerHaltReason`'s three wordings and their `lym adopt` way forward;
  `handedOverStop` skips with no seam or pushes skipped and is transient on an unreadable owner; only a handed-over answer becomes a halt.
  It takes `ReconcileStop`'s answer of card 2 as a fact.
- `LockRecheck` holds `recheckLock` and `parentGuard.stillHeld`: unreadable halts `HaltLockUnreadable`, found and the same run goes on, otherwise `HaltLockNotOwned`; each reason keeps `LandingStopPrefix` and its way forward.
- `NextPreVerifyStep` holds `preVerify`, `otherLockHolder`'s filter (the first alive entry with no error on the same parent and another run), `preVerifyTip`'s skips,
  `landedWhilePreVerifying`, `preVerifiedStands`, `preVerifiedAtTaskHead` and `checkGate`'s skip of a gate the pre-verify already passed at the task head.
- `HandOffSteps` holds `pushParent`'s order: handed-over stop, index row, notices joined with the local pattern's, then by `decideHandOff`'s answer either the records push and the done mark,
  or the head read (fatal on error) and `LandLocally`; then the attempts removal, the queue entry removal and the notice.
  `decideHandOff` stays in `landingshed` with its tier0 rows, and its answer is a fact here.

Each function has one tier0 table in `internal/landingcore/owner_test.go` (tier0, package `landingcore_test`) with literal expected values.
`landingshed` keeps every read and seam call in its order and acts on the answer; no `Deps` field changes.
The ledger hand-off keeps no flow (D6): `finalize_handoff_test.go` stays as a wiring test.
`internal/landingshed/finalize.go` shrinks: lower its entry in `cmd/lym#fileLengthRatchet` to the length the card leaves, or remove it at 1000 lines or fewer.
A new paragraph in `internal/landingcore/doc.go` names the family.
The four new tier0 tests add under 0.2 seconds to one tier0 run.

**ImpactSummary:** Owner, recheck, pre-verify and hand-off functions inside landingshed call the core with unchanged signatures; no caller outside landingshed changes.

**Commit:** 5: Move the owner, recheck, pre-verify and hand-off choices into internal/landingcore
