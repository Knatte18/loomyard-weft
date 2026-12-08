```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the set-shaped findings of this fix round.

Unchecked findings: none. F1 is `decision`-class and was not fixed. F4 asks for a single row, so there is no set to rerun.

no findings

- F3: the sites that state the `window_room` horizon share or "scores 1" are `pickorder.go`, `doc.go`, `template.yaml`, `docs/reference/claude-accounts.md` and `_lym/landing/summary.md`, and all carry the five-hour cap. The test expectations that name `window_room` did not need to change, since the package run passed.
- F5: no remaining text says that both factors are scored against an even pace. The "even pace" wording left over concerns `weekly_spend` alone.
- F2: the `**Door:**` line and the sentence under Design decisions are both in the description, which passed `lym loom validate-description`.

Throwaway repositories created: none.

Tool calls:
- Grep for "scores 1", the horizon share and `window_room` across `internal`, `docs` and `cmd`: my context held only the sites the fixer had opened.
- Grep for "even pace", "even reference" and "points an hour" across `internal`, `docs` and the description: my context lacked any sites outside the ones the review named.
