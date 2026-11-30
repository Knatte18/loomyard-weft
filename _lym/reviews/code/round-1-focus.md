---
round: 1
focus:
  - "internal/landingshed (finalize.go gateAndFix, verifygate.go passedByAnotherCall): does the condition for narrowing establish what the amended entry asks, that verify gates already passed on the same tree and the parent did not move? Settle which recorded commands can count as another call's pass (their scope, tiers and targets), and whether an up-to-date merge-in shows the parent's tip is one the landing gate passed."
  - "internal/landingshed: trace mergedUpToDate and overDiff through every way into gateAndFix (a second merge-in, a fixer's commits, a flaky rerun, a resumed process, a batch, a lone landing after a failed shared one). Settle whether any of them narrows a tree that should be gated whole, and whether any reader of the gate's command or its verified-tree entry is affected by the added --diff."
  - "gateslot.DiffCall with gate.yaml's keys: settle what the landing does for each key and command shape a hub can configure for the landing gate (a scope other than all, no tiers declared, joined calls, the dotnet scoper, carry: false tiers)."
  - "internal/gatecli --diff: settle how it combines with explicit targets, --all, --copies, --card, --base and the detached runner's start-or-join and carry identity, and whether the claim that the earlier verify passes carry into the narrowed call holds in the code."
  - "Documentation of the new behavior: settle whether every place that describes the landing gate as a whole-tree run, or lists gate test's flags (command help, package docs, specs, docs, stencils), agrees with the diff."
  - "docs/research/speed/gate-slot-count-2026-11-30 and the slot section of _lym/landing/summary.md: check the scripts against the stated method, and each conclusion against its own tables and limits, including the comparison of 2 and 3 runs side by side under the current settings."
  - "Scope against the entry's first part, which asks both to find the slot count and to set the hub's value to it: settle what the diff and the run's records show for the second step, and whether leaving it out is accounted for as the rubric requires."
---

Seed focus from the amended board entry, the commit messages, the diff and the change description.
The entry's two parts are the narrowed landing gate and the slot count measurement.
