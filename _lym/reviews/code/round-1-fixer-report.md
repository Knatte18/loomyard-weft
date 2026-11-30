---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The premise that the settle is keyed on the park mark is false: DependencyAwait parks only while the record holds no merged tip, and unparks before it merges (internal/loomshed/dependencyawait.go:102-127), so no record holds both. The proposed change made the Plan-Write settle unreachable, against D6's 'a goto to Plan-Write while the record holds a merged tip and is not settled'. The settle stays independent of the mark, and only the real half is fixed: a retried goto reads the committed record's owed settle and commits it. The proposed 'settles nothing' row is not made; its opposite is."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed extra passes through h.pass() build a new producer each time, which is a new process, so each would reset the count. The harness gained producer and passOf, and the resume passes reuse one producer."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Writing the typed committed record back through UpdatePlanAhead drops every key the type does not declare. The committed bytes are written back first, and the rewrite then runs over them."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "ParsePlanAhead did not wrap state.ErrDecode. Rather than matching its own message, it now wraps state.ErrDecode, and ReadRun matches that."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `cancelAside` sets `Park`; `TestCancelVerdict` has a `ParkedRunActs` row.
- F3, F7: `ClearParkMark` writes and commits only while the working or committed record holds the mark or owes the settle. A working record that is gone is restored from the committed bytes, only when the committed one is still parked.
- F3, F7 addition not in the review: `ClearParkMark` returns nil for a worktree with no records checkout. Reading the committed record up front otherwise failed `TestGotoAdmitted_SetsAsideInterruptedRuns`.
- F4, F6: new `TestParkedGoto_OverRealHub` rows for a held batten run lock and for a clear left uncommitted.
- F5: the resume-parked subtest runs further passes of one producer and stops at the cap again.
- F9: `AdmitRunning` returns a `release` that `Goto` defers; the loom admission holds the driver lock and batten's run lock until then. Tests assert both locks held at `Admitted` and released afterwards. The `goto` help names the parked run.
- F10: an undecodable plan-ahead record reads as no park mark, with a warning; the docs say the run then reads unparked to every caller.
- F11, F12, F13: package docs.
- F14: `TestStart_ResumeParkedSetsTheParkAsideOnlyForADrivenRun` (the former refusal test, now a table), a `ResumeParked` check in the `wire` test, and `TestArmAt_ActRuleSetsAParkAsideOnlyUnderResumeParked` for the `armAt` site, which the proposal left unpinned.
- F15: `ParkedOverLanding` row in `TestDerive`.
- Gate repair: comments the round added in `internal/battencli/cancel_test.go`, `internal/loomcli/aheadawait_integration_test.go` and `internal/pairteardown/doc.go` were wrapped mid-sentence or over-long. They are now rewritten as shorter sentences, one per line. No code or assertion changed.

Tier 0 and tier 1 passed over the changed packages before the gate repair: tier 1 over `internal/loomcli`, `internal/battencli` and `internal/pairteardown`.
After the repair, tier 0 passed over those three packages; tier 1 was not run again, since only comments changed.

## Red checks

Each was run with the covered code broken, then restored.

| Test | Break | Failure |
|---|---|---|
| `TestCancelVerdict/ParkedRunActs` | `Park` dropped from `cancelAside` | wait, parked |
| `TestReadRun`, undecodable record | decode swallow not clearing the error | read error returned |
| `TestInnerRun_RespawnCapStopsWithoutProgress`, resume-parked | reset on every `Call` | spawns 7, want 6 |
| `TestDerive/ParkedOverLanding` | `Parked` excluded for a landing child | landing |
| `TestGoto_RunningRunRefusedUntilPaused`, release count | `defer release()` removed | ran 0 times |
| same, error case | release deferred only after the error return | ran 0 times |
| same, release order | release called at once | ran before `Admitted` |
| `TestWire_BuildsLazilyForANonexistentTaskWorktree` | `ResumeParked` not wired | false |
| `TestArmAt_ActRuleSetsAParkAsideOnlyUnderResumeParked` | `armAt` passes no `Park` | wait, parked under the flag |
| `TestStart_ResumeParkedSetsTheParkAsideOnlyForADrivenRun` | `c.resumeParked = true` removed | false |
| `TestParkedGoto_OverRealHub`, batten lock held | batten lock not taken | goto succeeded; locks assertion failed |
| same, driver lock free after that refusal | `releaseDriver()` dropped on the batten-held branch | driver still held |
| same, uncommitted clear | committed-mark branch disabled | committed mark kept |
| same, uncommitted settle | owed-settle condition removed | committed not settled |
| same, halted unmarked settle | early return keyed on the mark alone | committed not settled |
| same, working record gone | restore writes `{}` | undeclared key lost |

## Self-check

All four forks returned a report. `fix-affected-set` listed no finding left unchecked.

- fix-proposal, BLOCKING, settle unreachable behind the mark-keyed early return: fixed as proposed, and a record that is gone is not restored for an owed settle alone.
- fix-proposal, LOW, restore drops undeclared keys: fixed as proposed (one change with the next line).
- fix-code-correctness, LOW, restore drops undeclared keys: fixed as proposed.
- fix-code-correctness, LOW, release not called when the admission also returns an error: fixed as proposed.
- fix-code-correctness, LOW, a leaked driver lock on a refusal goes unseen: fixed as proposed.
- fix-consistency, LOW, loom `goto` help says a running run is refused: fixed as proposed.
- fix-affected-set, LOW, the same help text: fixed as proposed (one change with the line above).
- fix-consistency, LOW, respawn harness doc: fixed as proposed.
- fix-consistency, LOW, a bool in the seam-presence table: fixed as proposed.
- fix-consistency, LOW, over-long doc line: fixed as proposed.
- fix-proposal, LOW, the decode swallow reaches every `ReadRun` caller: fixed with an own change; the behaviour F10 asks for stays and the docs now state its reach.

## Disputed

## Deferred

## Rulings
