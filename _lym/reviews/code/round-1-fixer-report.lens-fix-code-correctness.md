```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the correctness of the code changed by the F1, F3 and F4 fix.

no findings

I traced these by hand:
- **Newline row:** `decode marker: yaml: unmarshal errors:\n  line 1: cannot unmarshal` flattens to the expected last line. With the old `waitErr.Error()` the newline stays, so the row fails.
- **Single-line errors:** the existing `permission denied` row and the `RunningHookFails` row render unchanged.
- **Running fallback:** the new constant matches the replaced test expectations. No signature changed.
- **Help text:** the paused, blocked and failed claims match the branches of `checklistWaitLine`.

I made no tool calls.
