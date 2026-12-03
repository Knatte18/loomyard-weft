```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the single change, `**Blast radius:** orch` → `shuttle` in `_lym/landing/summary.md`.

no findings

- The changed line agrees with the summary body: the `## Orphan sweep` section already attributes the keep to `Runner.start` and the spec's `ResumeRunDir`.
- `lym loom validate-description` returned `ok: true` on the edited file.
- No other blast radius statement was found in the `_lym` markdown, YAML or JSON files outside `reviews/`.

Tool calls (1 of 6):
1. Grep of `_lym` for "blast radius" outside `reviews/`: my context lacked whether another record states the radius.

No throwaway repositories created.
