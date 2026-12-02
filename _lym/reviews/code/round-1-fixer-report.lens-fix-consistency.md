```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- **Spec `cost_line` (line 60):** it now matches the stencil (`raddle-template-agent.md:57`) and the Raddle-Review rubric (`loom-rubric-raddle-review.md:39`). The `line` at spec line 65 belongs to the separate proposal-level `cost` object. No text asks that field to carry the split reason, so leaving it unchanged is consistent.
- **`code-tests` pin:** the dropped pinned sentence still lives in `template.yaml` and the rubric. Only the assertion was removed, so there is no stale twin.
- **`TestCheck` rows:** the summary's Tests paragraph now describes the retained rows. The merged row's name matches what its two mutations do.
- **Blast radius:** `loom` matches the summary's own Review lenses section.

Throwaway repositories created: none.

Tool calls made:
1. `grep` for "what the figure rests on" and the dropped sentence across `contracts/` and `internal/`. My context lacked sibling occurrences of both phrases.
2. `grep` of the stencil and rubric for `cost_line`, plus a print of spec lines 62-70. My context lacked the stencil and rubric text and the `cost` object block.
