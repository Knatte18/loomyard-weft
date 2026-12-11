```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking that the F8 edit to `_lym/landing/summary.md` agrees with the code and covers every claim F8 names.

Unchecked sets: none. F8 is the only finding in the change set. Each claim its `fix` lists is covered, and agrees with the signatures, callers and tests already shown in context:

- the `RevivalWrap` and `SetRevival` signatures
- the filter order
- the three callers
- the control-character refusal
- the test bullets and their tiers
- the "until the lym build changes" sentence

F9 is a `decision` finding and was left to the parent.

no findings

Further tool calls: none. No throwaway repositories created.
