```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out as proposed.

**Findings**

1. **MEDIUM: F10 drops the cause of a failed start.** Changed text: `runBrokeredUngatedStart`'s `errors.Is(err, shuttleengine.ErrNotStarted)` branch (`return brokeredResultOf(result)`) together with `startBrokered`'s strand-less branch.
   - **Case:** a tented `lym shuttle run` or gatefixer start whose provider stops on its setup or login screen.
   - **Before:** `failedRun("%v", err)` recorded the whole start error, including the screen, the engine's way forward and the last pane lines.
   - **Now:** the host records only the outcome and run directory, and discards `err` without logging it. The caller sees `shuttle: brokered run <id> started no strand: shuttle: the provider never became ready`.
   - **RunGated:** `StartError` holds only that generic text and `SetupScreen` is false. The review's "as RunGated classifies it" does not hold, since `RunGated` also sets `StartError` and `SetupScreen` (`run.go`).
   - **Possible fix:** carry the start error text, and whether it was a setup screen, in the recorded result, and have `startBrokered` wrap them (`ErrSetupScreen` beside `ErrNotStarted`).

No other proposal broke in the cases I tried. For F1, every recipe that has `TentedStep` declares `contract: loom`, so the host runner's loom-only refusals do not reject it.

**Tool calls**
- `grep` of `armServing`/`arm`/`armAt` in `arm.go`: my context lacked whether the host step applies recipe refusals.
- `grep` of `refuseUnservedRecipe`/`refuseVerbOffRecipe`: the refusal bodies were not in context.
- `grep` of `serviceOfRecipe`/`recipeIsLoom`, plus `RunDir:` in the broker handler: the classification was not in context.
- `grep` of `IsLoom` in `loomrecipe`: its criterion was not in context.
- `grep` of `^contract:` in the recipe YAMLs: which recipes are loom was not in context.

No throwaway repository created.
