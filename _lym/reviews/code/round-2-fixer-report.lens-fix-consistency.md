```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set (summary, research README, report preamble) for stale or disagreeing twins.

No findings.

- No "halved" claim about `internal/hubreconcile` remains in `docs/research` or `_lym/landing`.
- `a3876199d` no longer appears in `summary.md`, so no after-figure there is still pinned to the old commit.
- The three "36 to 23" statements (summary title, `README.md`, report preamble) agree with each other and with the Count table's `Ensure` row.
- One thing outside the diff, left unchanged: `report.md` still carries the baseline rows `23 | 114` (lines 267 and 331). These are a measurement record and should stay as measured.

Tool calls (1):
- `grep` over `docs/research` and `_lym/landing` for leftover "halved", "36 to 18" and `a3876199d` wording, to confirm no twin was left stale. My context held only the edited lines, not the surrounding files.

No throwaway repositories created.
