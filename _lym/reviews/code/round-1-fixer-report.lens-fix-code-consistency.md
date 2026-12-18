```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fixer's F1, F2 and F4 changes for agreement with their surroundings.

**MEDIUM — `_lym/landing/summary.md`, first bullet under `## Design decisions` (line 31 onward).**
- It still says "No reinterpretation ships: `claude.pacing.fallback_cap` keeps its meaning as a count".
- The fixer changed `**Door:**` to `one-way` because F2 says the cap's meaning changed: it no longer holds below `fallback_from`.
- The summary now contradicts itself.
- The bullet's last sentence, "A machine that wants the old hold at any use sets `claude.pacing.fallback_from` to 0", concedes the change, so the bullet reads as both.
- Evidence: the unedited bullet text in my context, and `grep` found only that one `fallback_from` mention in `## Design decisions` (line 34).
- F2 asked only for the door change, but the sibling bullet now disagrees with it.

**No other findings.**
- **F4:** the three-`filepath.Dir` pattern appears nowhere else for account directories. The matches in `internal/fabricengine/clone.go:89` and `internal/shuttleengine/codexengine/skillload.go:222` are unrelated paths.
- **F4:** `hubNameOfAccountDir` is called at one site, `forecast.go:212`. It still returns an empty name for an empty directory, because `HubOfClaudeAccountsDir` returns "" and `hubName("")` returns "".
- **F4:** `filepath` is still used in `forecast.go` through `hubName`.
- **F1:** `grep` found no remaining `running build N; reserved Darn-Write` text in `docs/` or `internal/`.
- **F1:** the summary's new example matches the `forecast_test.go:224` form.
- **Docs:** `docs/reference/claude-accounts.md:182` and `:263` agree with `fallback_from`.

**Calls made (1):**
- One `grep` over `internal/`, `docs/` and `_lym/landing` for twin hub-layout inversions, stale refusal wording, and `fallback_from` and door mentions. My context did not hold the wider repository.
