# weaver reset records no Run-Transition, so the next resume waits for a dropped code tip

`weaver-reset-no-run-transition` · Note · bug, weaver, loom

Imported from [issue #436](https://github.com/Knatte18/loomyard/issues/436).

## What was seen

A darn run stopped at Weave because a begun batch held a card that gained a dependency through an `--amends-plan` decision.
The only way forward Weaver offers is `lym weaver reset`, which moved the task branch back to the start commit and dropped the batch's committed card (58413c7fd).
After `lym weaver reset` and `lym loom goto --to Plan-Burler-Review`, `lym loom resume` refused:

```
run "<slug>" cannot act: the code tip 58413c7fd... the run's last transition names is not on origin yet;
way forward: run "lym loom resume" again once the code push lands
```

The dropped commit is on no branch, so that push never lands.

## Cause

- The `code_tip` check in `runfsm/act.go` reads the newest commit carrying a `Run-Transition` trailer on origin's records branch (`fabricengine.OriginCodeTip` → `lastTransitionCommitOn`).
  That commit still named `Warp-SHA: 58413c7fd`.
- `weavercli/reset.go` commits its records without a `Run-Transition` trailer.
  `webstercli/reset.go` adds that trailer for this exact case; Weaver's reset has no equivalent.
- `lym loom goto` left `status.json` uncommitted, so it recorded no new transition either.
- After `CodeTipGrace`, dobby's `settleCodeTip` would run `ReturnToPreviousTransition`.
  The previous transition names the same dropped tip, so the give-up would most likely undo the goto and leave the same wait.

## Workaround

`lym loom commit-records` in the task worktree commits the dirty `status.json` with a `Run-Transition` trailer naming the current code tip.
Once the pusher has pushed the records branch, `lym loom resume` goes on.

## Expected

`lym weaver reset` records a transition naming the start commit, as `lym webster reset` does,
so the resume after it passes the `code_tip` check.
