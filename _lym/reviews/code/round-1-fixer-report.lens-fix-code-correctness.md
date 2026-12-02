```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code correctness (`tried` map, `noticeDryLanes` change, the new tests) by walking concrete inputs.

No findings.

- **`tried` in `startReady`:** Take candidates `[l1, a, l1, p1]` with `l1`'s spawn failing. `l1` is marked tried, and `startFirstPass` records the refusal and adds no flight. `a` then starts. The second `l1` is skipped. Tasks skipped earlier by `continue` or `break` are never marked, so they are still weighed at their queue place.
- **`noticeDryLanes` signature:** The `projectOf` parameter is dropped and the one call site is updated. `projectOf`, `memberProjects` and `projectRunGoing` are still used in the `startReady` loop, so nothing is left unused or broken.
- **Early notice:** The tick that starts a project's only task still reads the tick-start snapshot, where that task is released and startable, so it posts no notice. The next tick sees the task as running and posts it. That matches F4.
- **`TestStartReady_DryFastLane`:**
  - Phase one gives one notice across a restart.
  - The covered `paused` task of `p1` counts as startable, because `startableIn` ignores pauses. It clears the episode and spawns nothing, since `readyToStart` is false for a covered task.
  - The `held`-only tick then posts the second notice.
  - The `paused` tick clears the episode again, and the running-task tick posts the third notice. The fixer's break run showed this last step failing when the run-going condition was restored.
- **`TestStartReady_FastLaneSpawnRefused`:** The fixer's break run with `tried` removed gave `[l1 a l1]` against the wanted `[l1 a]`. With `maxRuns` 3 the retry is reachable, so the test fails with the defect in place.
- **`failSpawn` seam:** A nil map reads as false, so existing tests are unaffected. The error path returns before any channel use, and `startFirstPass` handles that return.

Tool calls: none; my context held everything the lens needed. I created no throwaway repositories.
