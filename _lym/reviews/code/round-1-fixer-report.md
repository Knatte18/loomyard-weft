---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The check and the failure are as proposed. The way forward is not: a hand run of the top-level test with --host local does not clear the failure, since the same call goes to the farm again and misses the same subtest, so the line says to give the test one name on both machines or give the farm what it lacks. The unrun tests are also added to the result's tool skips as the farm's, so the call's closing count does not report them as run."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The command in the description is the study's own, from docs/research/reed/typing-lag/report.md:60, which adds --host local and -v to the proposed one. Without --host local the measurement may run on the farm."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

Commits `965092e93` and `4ad6c1472`.

- F1: a run record that lists `farm_skips` now also holds `held_tests`,
  and `expectedFarmSkips` takes a held top-level test from the newest record that did not hold it.
- F3: farm skips added to a result that reports this machine's skips are marked, and get a line of their own naming the farm.
- F4: a passing local run in which a moved test never ran now fails the tier.
- F5: counters keep counts per test, and the merge takes every run of a test from one machine.
- F6: `farmdoc.go` and the description limit the claim to the first send of the worktree.
- F7: the wait and holder records of the run beside the farm end in `(tests the farm skips)`.
- F8: the description names `TestTypingLag` as not run, with its command.
- F9: `farmdoc.go`, its keep-off list included, and `docs/gate-farm.md` name the expected tests.
- F10: `SkippedRerun.End` is gone.

No test was added or changed, so none was red-checked.
The rules of F1 and F4 have no test of their own case.

Passing runs after the last code change: `lym gate test --guards ./internal/gatecli`,
and `TestFallbacksOverAScriptedFarm` in tier 1.
Before the self-check changes, tier 1 of `./internal/gatecli` and `./internal/gateslot` passed whole,
as did `--guards` over both.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the docs left out F4's new failure: fixed as proposed.
- fix-code-consistency, LOW, "counts once" is wrong under `-count`: fixed as proposed.
- fix-proposal, LOW, F4's way forward does not clear the failure: fixed as proposed.
- fix-proposal, LOW, F8's command lacks `--host local` and `-v`: fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
