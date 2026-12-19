```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 fix, the reworded `land_notice` comment in `internal/dobbyengine/template.yaml`.

no findings

I traced the new sentence through `rememberRuns`, `landNoticeClass`, `deliversBatched` and `settleLandNotices`, with `land_notice: on` and `orch_wake_batched` listing `landing`:

| Input | Class | Delivery | Matches the comment |
|---|---|---|---|
| Non-motif landing that changed files | `landing` | batched | yes |
| Ended without landing, motif or not | `hand-back` | wakes the orch | yes |
| Landed motif run | `hand-back` | wakes the orch | yes |
| Empty landing | `hand-back` | wakes the orch | yes |

If `beam.yaml` fails to load or the event append fails, the `landing` line is posted and wakes the orch. These are failure fallbacks, which the key comment does not need to state.

The fix changes only comment text. It has no changed signature, caller or added test to check.

No tool calls made, and no throwaway repository created.
