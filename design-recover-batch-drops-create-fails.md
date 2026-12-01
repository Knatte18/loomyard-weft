# recover-batch still fails create-not-done after the parent recorded --drops-create

`recover-batch-drops-create-fails` · Note · bug, webster

## Seen

A Webster batch stays `failed` on a `create-not-done` finding after the parent recorded `--drops-create` for the target, and the run halts blocked (issues #321, #318).

In order (task `cuttings-cell-state-rheology`):

1. `record-batch 01` refused with `create-not-done` on card 3: the Create target no longer resolved because a later commit renamed the test.
   The refusal also warned `2 fork transcripts count toward the batch - expected exactly one; treating as a fork-error-then-re-fork with no intervening record-batch call`.
2. `recover-batch 01` said the batch waits on its parent and named `lym loom decision add --drops-create` as the fix.
3. The parent recorded `--drops-create` and ran `recover-batch 01 --answer "..."`.
4. `recover-batch` refused again with the identical `create-not-done` finding.
   Its way forward was `lym webster reset --to batch-start --batch 01` or `reset --to start`, not the done-check skip the earlier message promised.
5. Webster halted blocked with `escalation-to-human`.
   A later step halted again: `batch 01-rheology-at-state is failed and has had its 2 recoveries, so a Master would only end the run stuck on it`.

A second run shows one cause:
`lym loom decision add --drops-create <target>` accepts a target that matches no Create target of any card and records it without a warning.
The parent dropped `NORCE.Models.Tests#WellboreConfigurationMapperTests.X()` while card 3 spells it `plan:NORCE.Models.Tests#...`.
The recovery then refused on that target and used up the batch's last recovery.
A second drop with the `plan:` prefix was accepted, but nothing re-runs the done-check on the current head, so the only way forward was `lym webster reset --to batch-start`.
That discards every commit of the batch: eight commits, all six cards built, the batch gate passed.

The earlier refusal said that recording the drop makes the done-check skip that target.
So either the recovered batch does not re-read the decision record, the drop's target spelling (the `plan:` prefix, the `#` unit form, the parameter list) is matched differently from the finding's target, or the failed-batch state is checked before the drop is applied.

## Idea

1. Make `--drops-create` refuse, or normalise, a target that matches no card's Create target as the card spells it, and name the closest match.
2. Make `recover-batch` apply a recorded drop before it re-runs the done-check, and have the refusal say when a recorded drop did not match a target and why.
3. Give a terminal-failed batch whose only blocking warning is a done-check finding a verb that re-runs the post-batch checks on the current head without spending a recovery, so a parent decision made after the failure clears it without a reset.
4. Say which transcripts the fork-count warning counted, or drop it when it has no effect on the verdict.
