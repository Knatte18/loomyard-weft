---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Half built. Done: waiting commands now run with the collector's growth target at 50 (Goal point 3). Not done: Goal point 2, folding a process that only waits into the process it waits on and loading only what a verb needs. That redesigns how runs are driven and supervised across modules, and no heap profile says which state each kind holds. Closing it takes the parent's call: narrow the Goal to what is built, or send the run back to plan the folding."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1 (part): `clihelp.WaitingProcessAnnotation` marks the waiting commands, and `boundWaitingHeap` in `cmd/lym/main.go` sets the growth target to 50 for them unless `GOGC` is set.
  Marked: `run` and `step`, `loom drive`, `loom checklist`, `loom pusher`, `creel hook-wait`, `creel daemon`, `beam dobby`, `orch watch`, `reed watchdog`, `view serve`, `gate test`, `gate card-verify`, `gate run-detached`, `gate farm listen`, `webster await-batch`, `webster run`, `burler run`, `shuttle run`.
  No test covers the marking or the call, which runs only outside a test binary.
  No measurement shows how much memory this saves.
- F3: cut the measured figure from the `objectCacheSize` comment.
  The change description now says the cache attribution is inferred, with no heap profile.
- F4: only a read that looked up an object restarts the idle wait.
  `TestGoGit_StandaloneRepo` now reads a ref halfway through the idle period.
  Red-checked: with the release armed on every read it failed with `cache.Get(...) after an idle period = cached; want dropped`.
- F5: `releaseIdle` returns without clearing when the store was armed less than `objectCacheIdle` ago.
  No test covers this race.
- `_lym/landing/summary.md` describes these changes and passes `lym loom validate-description`.

## Self-check

- fix-code-correctness, LOW, `GOGC` overridden: fixed differently from the comment-only option; a set `GOGC` now stands.
- fix-code-consistency, MEDIUM, waiting processes left unmarked: fixed differently.
  `creel daemon`, `orch watch`, `reed watchdog`, `view serve`, `webster await-batch` and the blocking `run` verbs are now marked.
  `peer serve` (a switch), `reed follow` (one-shot) and `beam chase-wait` (records a time and returns) do not wait.
- fix-code-consistency, LOW, stale description title: fixed.
- fix-proposal, LOW, `releaseIdle` comment true only of a read that looked up an object: fixed.
- fix-proposal, LOW, `GOGC` overridden: fixed, merged with the first line.
- fix-proposal, LOW, marked commands also do work in process: fixed differently.
  The comments say "mostly waits"; the target is still set at process start, since one setting point covers every wait of a command.
- fix-proposal, LOW, `creel daemon` and `webster await-batch` unmarked: fixed, merged with the second line.

## Disputed

None.

## Deferred

- F1, Goal point 2: see its reason above.
- Gate failure after this report's first version, not a code fault and not fixed: the verify command exited 1 because a tier0 step was refused.
  The farm on `septim` runs lym build `8989ffc8c7a7`, the hub runs `d99d7cde19f6`, and this machine holds no verified release.
  No change in this worktree closed it.
  The parent reports that `septim` now runs build `d99d7cde19f6` and takes this hub's gate runs again, with `gate_host` left at `farm`.
  The log shows no failed test, and its tier1 and tier0 vet steps exited 0.
  See `.lym/verify/verify-5.log`.
- Test cost budget, not a review finding: two of this fixer's `lym gate test --tier 1` runs over the changed packages reported `github.com/Knatte18/loomyard/cmd/lym` at 45 to 49 CPU seconds against a baseline of 11.9 (18.9 allowed).
  A run with the `boundWaitingHeap` call removed also measured about 45.
  The verify run's tier1 step exited 0 with no budget finding.
  The cause of the difference is unknown, and no baseline was raised.
- The `lym gate test --guards` call each commit requires passed on the final tree.
  An earlier tier1 run skipped 10 tests on the farm for a missing host capability.

## Handed to the parent

None.

## Rulings

None.
