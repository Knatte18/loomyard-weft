---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The mailbox is now read once when no old relay.json exists, guarded by the new took_over flag. takeOver does not return early when the flag is set: that would end the retry of a failed removal of the old relay.json and would ignore a record the old module wrote later."
  - id: F3
    disposition: fixed-differently
    reason: "The note stays owed only while the run's status does not read, is not written, or stands at another halt. The proposed NoteOwed for every operator-step halt would retry for good a halt whose status reads and names no step. The hold's reason placed before the step was read still names the halt alone."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "No TakenOverEscalatedSent list. The takeover posts nothing: it merges each owed line into the relay record as escalation_owed, and a later tick step posts it and clears the flag. The sent entry stays in the record as refused, so a retried merge does not owe it again."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The forward file is not moved: the orch was already mailed its old path, so a move would leave an unread forward naming a missing file, which the orch reads as needing no action. The relay instead renews the file's write time each tick while the taken-over entry stands, so the module's age prune leaves it."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Both help texts name the run relay's mail alone. The proposed 'or the autonomy module's mail' names a source that carries no pull-request or description step."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## What changed

- F2: `internal/relayengine/takeover.go` (`markTakenOver`), `relay.go` (`TookOver`).
  `TestRelay_TakesOverTheOldModulesRecordAndMailbox` gained a world with no old record.
  Red check: with the not-found path returning nil, it failed with no run-post forward.
- F3: `held.go`, `usernote.go`. `TestRelay_HoldsAHaltOnlyTheOperatorSettles` gained a status that fails on the first notice.
  Red check: with `NoteOwed` set only for a named step, it failed with 1 note filed, want 2.
- F5: new `internal/dobbyengine/export_test.go` and `knockoff_relay_test.go`
  (`TestOperatorStepHalt_HoldsTheRunAndNotesTheStepOnce`, tier1).
  The relay places the hold from the run's stamped hand-back, then the dobby ticks over the held run.
  Red checks: with no note owed, it failed with 0 notes filed.
  The no-chase assertion has two guards, the hold and the `settle: operator` verdict.
  With both broken it failed with one chase line.
  The no-nudge and no-piecer assertions were not red-checked: the child is blocked, so no nudge applies to it.
- F6, F7: `takeover.go` (`takenOverHolds`, `sendEscalatedRounds`), `held.go` (`EscalationOwed`), `mailbox.go`.
  `held_test.go` now starts with no orch strand and expects one line after two later ticks.
  Red check: with the takeover erroring while no orch is recorded, the test failed at its first tick.
  A repeat after a failed post or record write was not tested.
- F8: `prune.go`. The takeover test asserts the renewed write time.
  Red check: with the renewal disabled, it failed on the file's old time.
- F9: `docs/overview.md`, then the same wording in `contracts/stencils/stencils.go`, `internal/dobbyengine/template.yaml`,
  `relayengine/wait.go` and `answerer.go`.
  Comments in the relay's own tests that say "the module" are unchanged.
- F10: `internal/beamcli/cli.go`. `contracts/orchrole/orch-role.md` keeps its two-source wording.
- F11: the named test names and comments, and `TestHubDobbyDeps_RunLinesGoOutThroughTheRelay` with its subtest.
- F12: the log prefixes, and two comments in `relay.go` that named the module.
- `_lym/landing/summary.md`: the takeover and forward-file lines now match F2, F7 and F8; `lym loom validate-description` passes.

Final gate: `lym gate test --guards` over `relayengine`, `dobbyengine`, `beamcli` and `contracts/stencils` passed,
and `--tier 1` over `relayengine`, `dobbyengine`, `beamcli`, `orchcli` and `creelcli` passed.

## Self-check

- fix-code-correctness, LOW (F5 silence assertions do not depend on the hold): fixed.
  The test's header now says what it asserts, and the chase assertion was red-checked with both guards broken.
- fix-code-consistency, MEDIUM (`summary.md` false after F8, incomplete for F2 and F7): fixed.
- fix-code-consistency, LOW (answerer twins in `template.yaml` and `stencils.go`): fixed.
- fix-code-consistency, LOW (run-lines test still names the module): fixed.
- fix-code-consistency, LOW ("the module" for the relay in `wait.go`, `answerer.go` and tests): fixed differently.
  Production comments are renamed; the relay tests' wording and `module` variables are left.
- fix-proposal, LOW (F5 assertions not red-checked): fixed, merged with the correctness finding.
- fix-proposal, LOW (F10 help names the autonomy module): fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
