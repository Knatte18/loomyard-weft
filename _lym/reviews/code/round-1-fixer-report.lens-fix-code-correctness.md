```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: trace each changed function or branch with a concrete input, including a failure of each call it makes, then check the callers and the new tests.

**No findings.**

- **F1, `websterRunResult`:** `Gate == nil` records no verdict, `Passed` records "pass", and a failed gate records "fail". `runBrokeredWebster` still builds the same `Outcome` and `Answer`. The tier-0 test failed with the pass assignment removed, so it catches the defect.
- **F2, `armServing`, `armForRecipe` and `requireTentedRelaunch`:**
  - `arm` still passes `true`, so the `lym loom` path is unchanged. `armFor` still arms with the recipe check.
  - With `false`, `armAt` skips `refuseUnservedRecipe` and `refuseVerbOffRecipe`. `resolveRunID("start")` is not a generic verb, so no seed refusal applies.
  - `resolveRecipe` reads the seed and falls back to tapestry when there is none, and `loadRouting` and the wiring were reached for batten in the tier-1 run.
  - The tier-1 test failed with `true` restored, showing the recipe refusal. Its absence assertion does catch the defect.
  - A seed naming an unknown recipe would still fail in `loadRouting` with a different message. That path was not reachable before either.
- **F4, `brokeredRuns`:** an unreadable `result.json` now logs a warning and skips that run. The other `return nil, err` paths are unchanged.
- **F5, `spawnRunner`:** `root, err :=` introduces `root` and reuses `err`, so it compiles, and the later `binary, err :=` is fine. A `shuttleRunRoot` failure now returns before the run directory, the spawn and the register, so a retry cannot start a duplicate.
- **F6, `list`:** `continue` leaves `RunDir` empty for the broken strand. The listing slice is shared with `action.Listing`, which is harmless.
- **F7, `checkSpecRequest`:**
  - The `""` anchor passes, and the three `render.Anchor` values pass. Any other anchor is refused with `RuleSpecField`.
  - There is no import cycle, since `strandbroker` already imports `reedengine`, which imports `render`.
  - The legacy spellings "below-parent" and "top" are now refused. They were never mapped on this path, because `shuttleSpecOf` casts the string without `UnmarshalJSON`.
  - The test failed with the check disabled (2 failures: the `TestDecide` row and its parent).
- **F9:** doc and overview text only.
- **F10, `runAndSync`, `RunAndSync` and `RunE`:**
  - The busy refusal, the `run ERROR` and `run <outcome>` labels, and both composed messages are text-identical to the old `RunE` strings, since `%w` and `%v` print the same.
  - `committed` is false on busy, where the old code printed only the error, so nothing observable changes.
  - The `errors` and `fmt` imports are still used.

Throwaway repositories created: none.

Further tool calls: none. The context already held every changed file and the red-check output.
