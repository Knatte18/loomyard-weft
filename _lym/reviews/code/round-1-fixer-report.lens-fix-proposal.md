```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed (fix-proposal lens).

1. **MEDIUM**: `PATTERN.md:6` (F8). The proposal changed only the index line, so the index now disagrees with its own background.
   - `pattern/PATTERN-language-table.md:3` still reads "code only behind a kind a row names, one registry per concern", the exact wording F8 judged wrong.
   - `pattern/PATTERN-language-table.md:56` ("or moves behind a kind a row names") concerns language literals, where a row-named kind is still right. Only line 3 is stale.

2. **LOW**: `docs/languages.md` Kinds table, new `counter` row (F5). The row makes `counter` one of the table's concerns, but the section just below says a new row names "its files facts, and for each concern the kind that fits" (`docs/languages.md:123`). A row cannot name a counter kind. The new cell says "a hub's tier names the kind, not a row", but the "Adding a language" sentence now includes it anyway.

I built no failing case for the other proposals (F1–F4, F6, F7, F9, F10).

Tool calls:
- One `grep` for sibling wording of the changed phrases, plus a read of `pattern/PATTERN-test-stand-ins.md`. My context had neither the `PATTERN-language-table` background nor the stand-in rules F1 rests on.

No throwaway repositories created.
