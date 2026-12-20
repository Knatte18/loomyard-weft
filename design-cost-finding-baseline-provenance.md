# gate cost budget finding does not say what the baseline was measured on

`cost-finding-baseline-provenance` · Task · enhancement, gate · draft

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md), [`cold-restore-bytes-in-lym`](design-cold-restore-bytes-in-lym.md), [`farm-refuses-during-deploy-gap`](design-farm-refuses-during-deploy-gap.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`gate-test-output-hint`](design-gate-test-output-hint.md), [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md)

Imported from [issue #519](https://github.com/Knatte18/loomyard/issues/519).

## What happened

`lym gate test --tier 1` reported `cmd/lym` at about four times its CPU baseline, with every test passing.
From the fixer's friction note:

> The finding does not say what the baseline was measured on or whether the parent tip shows the same cost, so telling the change's share from an existing rise took an extra run with one line removed, and the cause is still unknown.

## Why it is abnormal

The finding asks the agent to cut the cost or raise the baseline, but gives no way to tell whether the change caused the rise.

## What to do

State in the cost budget finding where and on what the baseline was measured (commit, host class).
State the parent tip's cost for the same package when it is recorded, or name the way to get it.

Provenance: lym-idle-process-memory/burler-code-r1.md
