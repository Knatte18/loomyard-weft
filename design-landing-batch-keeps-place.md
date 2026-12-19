# Landing batch keeps its place when its gate fails without a test failure

`landing-batch-keeps-place` · Task · bug, loom, gate, landing · draft

Depends on: [`test-cut-gate-report`](design-test-cut-gate-report.md), [`test-cut-loom-plan`](design-test-cut-loom-plan.md), [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`farm-refuses-during-deploy-gap`](design-farm-refuses-during-deploy-gap.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`gate-test-output-hint`](design-gate-test-output-hint.md), [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md)

## Seen

On 2026-12-19, test-fold-hubreconcile and land-notice-missing-on-landing joined the landing queue of `main` together at 22:20.
Their batch landing gate ended `failed` for both, with no test failing in it:
the farm refused the hub build during the deploy gap after the landing of 3b0b54f7f.
Each run then dropped out of the queue, and its Finalize ran its own landing gate again from scratch:
`lym gate test --gate finalize --host local`, a full tier2 on this machine.
Each landing of another run before them had already forced a rebase and a fresh landing gate.

## Idea

- A run that reaches Finalize holds its place in the landing queue until it lands or a test of its own fails.
  A batch gate that ends without a test failure, such as a farm refusal, keeps the batch and its gate mark,
  and the leader reruns the same batch gate on the farm, with no rebase and no new gate per run.
- A landing that moves `main` while runs wait in the queue takes the waiting runs into its batch,
  never lands ahead of them and leaves them to rebase and gate again.
- Finalize never falls back to `--host local` for its landing gate.
