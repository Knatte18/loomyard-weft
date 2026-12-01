# recover-batch still fails create-not-done after the parent recorded --drops-create

`recover-batch-drops-create-fails` · Note · bug, webster

Imported from [issue #321](https://github.com/Knatte18/loomyard/issues/321).

A Webster batch stayed `failed` on a `create-not-done` finding after the parent had recorded `--drops-create` for the target, and the run halted blocked.

What happened, in order:

1. `record-batch 01` refused with `create-not-done` on card 3: the Create target no longer resolved because a later commit renamed the test (quarry answered `not_found`, "the unit exists and the member is missing").
   The refusal also warned `2 fork transcripts count toward the batch — expected exactly one; treating as a fork-error-then-re-fork with no intervening record-batch call`.
2. `recover-batch 01` replied that the batch waits on its parent and named `lym loom decision add --drops-create` as the fix.
3. The parent recorded the decision with `--drops-create` on the old target and ran `recover-batch 01 --answer "..."`.
4. `recover-batch` refused again with the identical `create-not-done` finding for the same target; its way forward was `lym webster reset --to batch-start --batch 01` or `reset --to start`, not the done-check skip the earlier message promised.
5. Webster halted blocked with `escalation-to-human`.
   A later step halted again with: `batch 01-rheology-at-state is failed and has had its 2 recoveries, so a Master would only end the run stuck on it`.

Why it is abnormal:
the earlier refusal said that recording the drop makes "the done-check skip that target".
After the drop was recorded, the done-check still flagged it, so either the recovered batch does not re-read the decision record, the target string in the drop (the `plan:` prefix, the `#` unit form, or the parameter list) is matched differently from the finding's target, or the failed-batch state is checked before the drop is applied.
The run burned both recoveries on a state the documented fix should have cleared.

What to do:
reproduce with a Create target whose member was renamed, record `--drops-create` with the target exactly as the finding prints it, and run `recover-batch --answer`.
Make `recover-batch` apply the drop before it re-runs the done-check, and have the refusal say when a recorded drop did not match a target and why.
Also say which transcripts the fork-count warning counted, or drop it when it has no effect on the verdict.

Provenance: task `cuttings-cell-state-rheology`; notes `webster-refusal-record-batch-2.md`, `webster-refusal-recover-batch.md`, `webster-refusal-recover-batch-2.md`, `loom-halt.md`, `loom-halt-2.md`.


## From issue #318

Imported from [issue #318](https://github.com/Knatte18/loomyard/issues/318).

## Observed

`lym loom decision add --drops-create <target>` accepts a target that matches no Create target of any card, and records it without a warning.
In a run, the parent dropped `NORCE.Models.Tests#WellboreConfigurationMapperTests.X()` while card 3 spells the target `plan:NORCE.Models.Tests#WellboreConfigurationMapperTests.X()`.
The recovery strand's recover-batch then refused with `create-not-done` on that target, and that used up the batch's second and last recovery.
A second drop spelled with the `plan:` prefix was accepted, but nothing re-runs the done-check on the current head:
recover-batch refuses a third recovery, so the only way forward is `lym webster reset --to batch-start`, which discards every commit of the batch, eight commits with all six cards built and the batch gate passed.

## Idea

1. Make `--drops-create` refuse, or normalise, a target that matches no card's Create target as the card spells it, and name the closest match.
2. Give a terminal-failed batch whose only blocking warning is a done-check finding a verb that re-runs the post-batch checks on the current head without spending a recovery, so that a parent decision made after the failure can clear it without a reset.
