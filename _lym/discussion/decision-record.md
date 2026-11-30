## Goal

````markdown
Imported from [issue #313](https://github.com/Knatte18/loomyard/issues/313).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `/tmp/lym-1000/r5pg9/TestSmokeLifecycle875159440/001/container/warp-bare-LYMHUB/_bolt/.lym/logs`.

## What happened

A webster batch gate (`lym gate test --gate batch --card ...`) exited 1 on one failure outside any test.
The tier0 run of `internal/testkit/tmuxrec` failed because `tmuxkit.Main` found leftover `tmux` and `bash` processes referencing that package's run directory.
The fixture paths of those processes are named after `internal/reedcli` tests (`TestSmokeLifecycle`, `TestWatchdogReap`, `TestStrandNamingAndList`, `TestSmokeTeardown`, `TestSmokeStateRecovery`), not after tests of `tmuxrec`.
Excerpt of the gate output, long argv lines cut:

```
tmuxkit: process 2679607 left running by the package in /tmp/lym-1000/r5pg9 (deleted): ["tmux" "-f" "/tmp/lym-1000/r5pg9/lym-test-tmux.conf" "-L" "lym-warp-bare-LYMHUB-1f985493" "start-server"]
tmuxkit: process 2680725 left running by the package in /tmp/lym-1000/r5pg9/TestWatchdogReap1797805736/001/container/warp-bare-LYMHUB/warp-bare (deleted): ["bash"]
tmuxkit: process 2688315 left running by the package in /tmp/lym-1000/r5pg9/TestSmokeLifecycle875159440/001/container/warp-bare-LYMHUB/_bolt/.lym/logs (deleted): ["tmux" "-f" "/dev/null" "-L" "lym-warp-bare-LYMHUB-0afb53ef" "new-session" "-d" ...]
tmuxkit: process 2689179 left running by the package in /tmp/lym-1000/r5pg9/TestSmokeLifecycle875159440/001/container/warp-bare-LYMHUB/warp-bare (deleted): ["bash"]
FAIL	github.com/Knatte18/loomyard/internal/testkit/tmuxrec	2.116s
```

## Why it is abnormal

- A package fails for processes that its own tests do not appear to have started, so the red gate points at the wrong package.
- Every listed cwd is marked `(deleted)`, while `afterRun` removes the package's run directory only after the scan. The processes therefore seem to belong to an earlier directory at the same path.
- `internal/reedcli` reported `ok` in 0.337s in the same gate output, so its tmux tests do not appear to have run in that step.

Unconfirmed: a `reedcli` tmux-tier run left these processes behind, its run directory was removed, and the same directory name was in use again by `tmuxrec`.
Which run started them was not established.
Later verify runs in the same worktree passed `tmuxrec`.

## What to do

- Find which run left `reedcli` servers and panes alive after its run directory was gone, since its own end-of-package scan should have killed them.
- Make the leftover scan tell a process of an earlier, deleted directory from one of the current run (for example by the `(deleted)` cwd or the process start time), and report it as a machine finding instead of failing the package.

Provenance: task slug `fabric-core-merge-landing`, note `webster-master.md`.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - proc-start-ticks-no-independent-check (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
