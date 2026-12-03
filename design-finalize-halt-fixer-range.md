# Finalize spent-attempts halt reports an empty fixer commit range and blames a failure no fixer saw

`finalize-halt-fixer-range` · Note · bug, landing

Imported from [issue #371](https://github.com/Knatte18/loomyard/issues/371).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `/.lym/verify/verify-9.log`.

## What happened

In one Finalize step:

1. The fixer repaired a failing landing gate in two attempts (`landingshed: fixer run ended mode=finalize end=fixed spent=2 cap=2`), committing its fixes.
2. The fix review approved that range (`landingshed: fix review ended end=approved`).
3. The parent branch moved, Finalize merged it again (with a conflict session), and the gate failed on a new, unrelated failure.
4. The run halted with:

```
landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; log: <worktree>/.lym/verify/verify-9.log; fixer commits: <X>..<X>; way forward: fix the failure on the task branch, then `lym loom resume`
```

Both ends of the `fixer commits` range are the same commit, the head after the second parent merge.

## Why it is abnormal

- The range is empty although the fixer had committed fixes earlier in the step, so it reads as "the fixer committed nothing" and points a human at nothing.
- "Still fails" reads as the fixer failing to repair this failure. It had repaired the earlier one, and no fixer ever saw the new one.
- An approved repair left no attempt for a failure that a later parent merge brought.

## What to do

- Leave the `fixer commits` clause out, or name the commits the fixer did make in this entry, when the range is empty.
- Say in the reason that the attempts were spent on an earlier, since repaired failure when that is the case.
- Decide whether an approved fixer range followed by a new parent merge should refill the attempts.

Provenance: task `status-line-row-kind`, note `loom-halt.md`.
