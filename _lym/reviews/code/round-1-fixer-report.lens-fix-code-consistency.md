```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 fix (Blast radius `parentlock` → `landing` in `_lym/landing/summary.md`) agrees with its surroundings and covers the finding's whole set.

Findings with an unchecked set: none.
F1's set is the callers of `ProcessAlive`. The fixer's grep found them in landingqueue, fabricengine, fabriccli, loomcli, battencli, hibernatecli, tendercli, orchcli and pairteardown. `landing` covers all of them, and line 3 of the summary still agrees with the new value.

The summary's `## Merge danger` section is the only place that states a blast radius. `lym loom validate-description` accepted the new value.

no findings

Tool calls:
- grep for `Blast radius` across `_lym` markdown outside the reviews: to find any second statement of the value left unchanged. My context held only `summary.md`.

No throwaway repositories created.
