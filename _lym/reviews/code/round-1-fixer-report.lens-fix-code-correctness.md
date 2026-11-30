```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix change set.

no findings

I traced each changed branch and signature against the code in context, with no further tool calls: the `Plan` fall-through create, `worthRetrying`, the `RegridAfterClose` retry and landed-desktop fallback, the `WhenPlaced`/`SpawnWatch`/`StartWatchFromIntermediate` double fork, the `watch-window --fork` path, the spared role and the new tests. I found no wrong result, broken caller or added test that would pass with its defect in place.

Tool calls: none.
