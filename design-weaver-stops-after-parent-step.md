# Weaver stays stopped after the parent took its step: reset and needs-parent re-entry

`weaver-stops-after-parent-step` · Task · bug, weaver, loom, stencil

Two Weaver bugs that leave a run stopped after the parent has taken the step its stop asked for.

## weaver reset records no Run-Transition, so the next resume waits for a dropped code tip

From [issue #436](https://github.com/Knatte18/loomyard/issues/436).

A darn run stopped at Weave because a begun batch held a card that gained a dependency through an `--amends-plan` decision.
The only way forward Weaver offers is `lym weaver reset`, which moved the task branch back to the start commit and dropped the batch's committed card (58413c7fd).
After `lym weaver reset` and `lym loom goto --to Plan-Burler-Review`, `lym loom resume` refused:

```
run "<slug>" cannot act: the code tip 58413c7fd... the run's last transition names is not on origin yet;
way forward: run "lym loom resume" again once the code push lands
```

The dropped commit is on no branch, so that push never lands.

Cause:

- The `code_tip` check in `runfsm/act.go` reads the newest commit carrying a `Run-Transition` trailer on origin's records branch (`fabricengine.OriginCodeTip` → `lastTransitionCommitOn`).
  That commit still named `Warp-SHA: 58413c7fd`.
- `weavercli/reset.go` commits its records without a `Run-Transition` trailer.
  `webstercli/reset.go` adds that trailer for this exact case; Weaver's reset has no equivalent.
- `lym loom goto` left `status.json` uncommitted, so it recorded no new transition either.
- After `CodeTipGrace`, dobby's `settleCodeTip` would run `ReturnToPreviousTransition`.
  The previous transition names the same dropped tip, so the give-up would most likely undo the goto and leave the same wait.

Workaround: `lym loom commit-records` in the task worktree commits the dirty `status.json` with a `Run-Transition` trailer naming the current code tip.
Once the pusher has pushed the records branch, `lym loom resume` goes on.

Expected: `lym weaver reset` records a transition naming the start commit, as `lym webster reset` does,
so the resume after it passes the `code_tip` check.

## Weaver's re-entered attempt is not told the parent settled its needs-parent stop

From [issue #437](https://github.com/Knatte18/loomyard/issues/437).

A Weave batch failed its drift gate on one intended cell, and the run stopped for the parent with `lym drift amend` as the way forward.
The parent ran `lym drift amend`, which recorded the amendment in `_lym/drift/scope.json`, and resumed the run.
Both attempts that started after the amend reported `NEEDS_PARENT` with no code change and did not let the batch gate run,
so the run blocked again on a stop already settled.
A read-only `lym drift check` on the batch head printed `would_pass: true`.

Cause:

- A `NEEDS_PARENT` report stops the attempt before the gate counts (`weaverengine/strand.go:244`),
  and the needs-parent stop re-enters the same batch on the same rung (`weaverengine/resume.go:378`).
- The re-entered attempt sees only the earlier failure through `{{.failure_digest}}` (`weaverengine/render.go:156`,
  the "Why this attempt exists" section of `contracts/stencils/weaver/weaver-template-batch.md`).
  Nothing tells it that the parent has since taken the step, so it repeats that only the parent's amend clears the gate.

Workaround: a `lym loom decision add --by parent` stating that the amendment is recorded and that the batch reports OK and lets the gate run;
decisions reach every batch prompt through `citedDecisions` (`weaverengine/render.go:233`).
Then `lym loom resume`.

Expected: the re-entry after a settled needs-parent stop tells the attempt which step the parent took,
such as the drift amendments recorded since the stop, and the attempt lets the gate run before it reports `NEEDS_PARENT` again.
