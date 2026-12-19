# Cost gate halts a run on baselines set by landings the branch lacks

`stale-branch-baseline-halt` · Note · bug, gate, loom

Imported from [issue #514](https://github.com/Knatte18/loomyard/issues/514).

## What happened

A run halted `blocked` at `Code-Burler-Fix` (anomaly `escalation-to-human`) in round 1, and again in round 2, on a cost-baseline finding in `internal/landingshed` measured on a branch that lacked the landings which set that baseline.
The halt reason says:

> The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/landingshed; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/landingshed; the branch lacks the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/landingshed

> tier1 github.com/Knatte18/loomyard/internal/landingshed rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 1534, 34 past the 1500 a baseline of 1250 allows, git calls 1534, 34 past the 1500 a baseline ....

> No rerun or fixer mends it, so the run stops here; way forward: send the run back to merge its parent branch, which holds the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/landingshed, then resume it

Round 1 reported the same with 1535 processes and git calls.

## Why it is abnormal

The gate judges a branch against a baseline set by commits the branch does not have, so the finding may not be the change's own growth.
lym names the remedy itself (merge the parent branch) but stops the run for someone to carry it out.
The notes do not show whether a merge was attempted between the two halts.

## What to do

Either compare a branch against the baseline that matches the landings it holds, or have the loop merge the parent branch and re-run the gate itself before it escalates.

Provenance: `test-growth-guard/loom-halt.md`, `test-growth-guard/loom-halt-2.md`
