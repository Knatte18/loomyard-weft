---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer-report, round 1

F2 is a `decision`-class finding held by the parent, so it is not fixed, disputed or deferred here.

## Changes

- **F1** (`internal/dobbyengine/module.go`, `moduleTick`): the intake interval is read only while `intakeagent.ReadRecord` finds no record.
  A standing record, or a record that does not read, leaves `IntakeInterval` zero; the read error joins the error `stepFailed` logs.
  Row `AProbeTickWhileAnIntakeRecordStandsGivesNone` added to `TestModuleTick` (`internal/dobbyengine/intake_test.go`).
  Red-checked: with the guard widened to `!standing || standing`, the row failed with `module tick input = {... IntakeInterval:1h30m0s}; want ... interval 0s`.
- **F3** (`internal/autonomyengine/handover.go`, `internal/dobbyengine/triage.go`): `Line.OperatorText` added;
  `postTriage` sets it to `triageLine(false, ...)` on the handed triage line;
  `handTriage` quotes it in place of `Text` on a `worktree-level` refusal.
  The flow test `TestModule_CarriesTheBoardPathAtFull` gains a `worktree-level` triage reply and asserts the mail's `kind: triage; verdict: operator` header and the proposal wording.
  The `OfTheWorktreesOwnLevelMailsTheLineWithTheRefusal` row of `TestTriageAgent` (`internal/dobbyengine/triageagent_test.go`) asserts the handed line's `OperatorText` words the proposal and carries no release ask.
  Red-checked: with the quote reverted to `line.Text`, the flow test failed at `mail 0`;
  with the `handed.OperatorText` assignment removed, the `TestTriageAgent` row failed at `triageagent_test.go:556`.
- **F4** (`contracts/orchrole/role-intake.md`): the intake report is named as the dobby's `[dobby intake]` line through the run relay, or at `full` the module's `[autonomy]` mail, as proposed.
- **F5** (`internal/beamcli/doc.go`): the triage seams conclude the agent; the module starts it with `lym board triage start` as a child in the dobby's worktree, under `<shortname>:AUTONOMY`.
- **F6** (`internal/autonomyengine/intake.go`, `internal/boardcli/intakestart.go`): `intakeStart` prints `waiting` and `left_out` with each refusal after the listing, through `output.ErrFields`.
  `runIntake` mails the waiting line on `!listing.OK` with a non-empty `Waiting`, through the new `mailWaiting`, which the no-agent path now shares.
  `TestModule_CarriesTheBoardPathAtFull` gains a failing start (`pathVerbs.startFails`) with a waiting issue, asserting no owed line, an error, and the second `#7` mail.
  Red-checked: with the failure path returning before the mail, the flow test failed at `mail 6 reads` (the tidy mail where the intake mail was wanted).
  The verb's change has no test of its own: reaching its failing start needs a real shuttle and orch.
- **F7** (`internal/autonomyengine/tidy.go`, `module.go`, `release.go`): `tidyMemory.Mailed` added;
  `handTidy` answers `OutcomeMailed` with no second mail when the memory reads mailed, and marks it mailed instead of deleting it after a mail.
  `Tick` runs the new `forgetMailedTidies`, which drops a mailed entry once its report file is gone.
  The flow test hands the same tidy line twice and asserts the mail count.
  Red-checked: with the early return disabled, the flow test failed at `handover_test.go:320` (`the module mailed 9 lines ... want 8`).
- **F8** (`contracts/stencils/beam/beam-template-intake.md`): the header names `lym board intake start` as the starter, run by the orch or the module's intake timer, as proposed.
- **Unused `runLymVerb`** (`internal/beamcli/lymchild.go`): not a finding of the review.
  The guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed on it, since no production code calls it any more.
  It is removed and its doc folded into `runLymVerbAs`.

Commits, in order: F1; F3, F6, F7 together (they share `handover_test.go`); F4; F5 with the `runLymVerb` removal; F8; then the two self-check follow-ups below.

## Self-check

No lens returned nothing; the three reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, BLOCKING: `handTidy` assigned into a nil `c.Tidy` once a report with removal list `none` was mailed. Fixed as proposed: nil-map guard added, and the flow test hands a `- none` report before any other, so the guard is reached.
  Red-checked: with the guard removed, the flow test failed with `panic: assignment to entry in nil map`.
- fix-code-correctness, LOW: the already-mailed early return assumes each report path is handed once. No change: report paths carry a UTC timestamp, so none repeats.
- fix-code-consistency, LOW: a sweep line carries no `OperatorText`, so the new doc over-claimed. Fixed with my own change: the `Line.OperatorText` doc now names triage lines alone.
  The sweep line is not given operator wording, since its text has no proposal variant and the review asked for the triage line.
  Duplicate of the fix-proposal lens's LOW finding on the sweep line.
- fix-code-consistency, LOW: `contracts/stencils/beam/beam-template-triage-agent.md:1` and `contracts/stencils/stencils.go:807` still said the dobby starts the triage agent. Fixed as proposed.
- fix-code-consistency: sets left unchecked by the lens were F4's other `contracts/orchrole` files and the tests that read `Tidy`. A grep of `contracts/orchrole` for `dobby intake` and `one report` finds only `role-intake.md:23` and `orch-role.md:49`, which lists `role-intake.md` for a `[dobby intake]` line and is left as it stands.
  No test outside the flow test was searched for the cache's `Tidy`.
- fix-proposal, LOW: the sweep-line gap above. Merged with the consistency finding.
- fix-proposal: no finding on F1, F4, F5, F6, F7 and F8.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached me this round.
