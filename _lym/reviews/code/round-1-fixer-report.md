---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The verb reads the decision again after every override, not only when the envelope shows the attempt concluded first: the self-check found that a conclusion still under way, past its mark check but before its envelope, could otherwise withdraw the decision while the verb reported arbiter_attempt_ended. endArbiterAttempt returns the verdict of an attempt that concluded first instead of a bool, so a decision no longer pending after the arbiter's own resume reads as applied, not withdrawn. The decision is read through shedadapters.PendingCirclingDecision as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The overridden mark is written during the start as proposed, but the row ends with no wait outcome: settleFresh reads the mark right after the start records the strand and stops the run there, so the wait the fix names never runs. The test loop overwrites onWait, so no setup can mark during the wait. The row still goes through handOnWith's overridden guard, and it fails once that guard is removed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Commits on the task branch:
`198257d1c` (F1, F2, F5, F6, F7), `23c474c87` (F3, F4), `2f86dcf5e` and `2f4cbb18c` (self-check fixes).
F8 is an edit to `_lym/landing/summary.md`, left for the loop to commit.

- **F1** (fixed differently, see frontmatter), `internal/loomcli/circling.go`.
  - `endArbiterAttempt` became `endArbiterAttemptAt`.
    After the mark it reads the attempt's envelope, and returns the verdict of a conclusion that was saved first with a cause other than `overridden`.
  - A new `decisionPending` dep reads `shedadapters.PendingCirclingDecision`.
  - After every end, `circlingVerb` reads the decision again:
    - a withdrawn decision refuses, naming `lym loom circling <verb> <slug>` to record it again;
    - when an earlier resume of the arbiter's own applied it, the verb succeeds;
    - after a failed end, a decision no longer pending refuses, naming both outcomes and `lym loom status`;
    - a decision that does not read refuses, naming a re-run;
    - a failed end whose decision stands keeps the old refusal, which says the decision stays recorded.
  - An attempt that concluded first is reported as `arbiter_concluded_first`, never as `arbiter_attempt_ended`.
  - New rows: two in `TestCirclingVerb_Records`, covering a conclusion that left the decision standing and a resume that applied it.
    Four in `TestCirclingVerb_Refusals`: concluded first and withdrew it; still concluding and withdrew it; failed end and no longer pending; decision unread.
- **F2** (fixed).
  - `endArbiterAttemptAt` reads the in-flight marker again after the mark, and stops the strand the arbiter has recorded since.
  - `settleExisting` in `internal/shedarbiter/call.go` reads the overridden mark before the deadline switch.
    When a strand guid is known, it stops that strand and hands on with cause `overridden`.
  - The `TestCall_Rerun` row about a gone strand became "an overridden attempt whose strand is live stops it without attaching": the strand is live, no attach happens, `old-guid` is stopped and the cause is `overridden`.
    The old row's attach no longer happens on that path.
  - The package doc in `internal/shedarbiter/doc.go` names the new stop.
- **F3** (fixed): `contracts/orchrole/role-run-calls.md` and `role-chases.md` now tell the orch to record over a live hold and resume once the stop's hand-on arrives.
- **F4** (fixed): `role-run-calls.md` says a hand-on with cause `overridden` is no fault, and the fault cause list leaves it out.
- **F5** (fixed differently, see frontmatter): a new `TestCall_VerdictOutcomes` row, "an overridden attempt's hand-on keeps a decision the rules close", expects cause `overridden`, one run stop and no withdrawal.
- **F6** (fixed): `internal/shedarbiter/doc.go` now says the marker lets the settling verbs tell the arbiter's call from the parent's override, and it counts four hand-on cases.
- **F7** (fixed): the `circling.go` file header, the `settlerRefusal` doc, the `circlingVerb` doc, the `Long` help and `internal/loomcli/doc.go` all say the verbs take any caller other than the run's arbiter as the run's parent.
- **F8** (fixed): `_lym/landing/summary.md` reads `**Blast radius:** arbiter`, and its behaviour and Tests sections describe this round's changes. `lym loom validate-description` passes.

Red-checks, each run through `lym gate test` in tier0 with `-run` naming the test:

- The `TestCirclingVerb_Records` concluded-first row failed with the result switch broken: `arbiter_attempt_ended` was present and `arbiter_concluded_first` was absent.
- The applied-resume row failed (exit 1, "withdrew it") with its case disabled.
- The `TestCirclingVerb_Refusals` rows each failed:
  - concluded first, and decision unread: exit 0 with the concluded-first branch skipped;
  - failed end, decision withdrawn: it kept "stays recorded" with the `!stands` check skipped on that path, and later it lacked "no longer pending" with its case disabled;
  - still concluding: exit 0 with the read limited to concluded or failed ends.
- The `TestCall_Rerun` live-strand row failed with the `settleExisting` branch disabled: cause `died`, one attach.
- The `TestCall_VerdictOutcomes` row failed with `handOnWith`'s overridden guard disabled: the decision was withdrawn, and the question named the withdrawal.

Every break was restored, and the gate passed on `./internal/loomcli` and `./internal/shedarbiter` before each commit.

## Self-check

- fix-code-correctness, MEDIUM: a decision the arbiter's own resume applied is read as withdrawn. Fixed: `endArbiterAttempt` returns the concluded verdict, and a resume conclusion counts as applied. After a failed end, the refusal names both outcomes.
- fix-proposal, MEDIUM: a conclusion still under way, with no envelope yet, could withdraw the decision while the verb reported `arbiter_attempt_ended`. Fixed: the decision is read after every end.
- fix-proposal, LOW: the same applied-resume case as fix-code-correctness's finding. Merged with it, fixed.
- fix-consistency, MEDIUM, and fix-proposal, LOW (merged): the role text named an `overridden` hand-on that some override paths never send. Fixed: both role files name the stop's hand-on, including the arbiter's own after `arbiter_concluded_first`, and a refusing call's way forward. The fault paragraph covers that hand-on.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
