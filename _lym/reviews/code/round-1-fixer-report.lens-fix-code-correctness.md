```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed.

no findings

The only change is the `**Blast radius:**` line in `_lym/landing/summary.md`, from `autonomyengine` to `autonomy`. No function, branch, signature or test changed, so there is nothing to trace or red-check. `lym loom validate-description` returned `ok: true` after the edit.

Further tool calls: none. Throwaway repositories created: none.
