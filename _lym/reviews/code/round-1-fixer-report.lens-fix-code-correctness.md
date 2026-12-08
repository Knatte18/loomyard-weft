```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check, through the fix-code-correctness lens, the code this round's fix changed.

No findings.

- **F7 (`underPark` in `offerDrafts`):**
  - A parked lone draft: `Of` answers the draft's own slug, so its pending entry is dropped.
  - A project whose draft member is parked, or which carries the park itself: `Of(member)` answers it, either directly or inherited from the project, so the entry is dropped.
  - A bundled-fixes draft under a parked project: `Of` inherits the park and the entry is dropped. This matches `planOffers`, whose `unparked` uses the same `Of`.
  - Planned slugs never reach this loop. The `Offered` entries are untouched, so an unchanged parked draft is still not offered again after an unpark.
- **F6 (per-unit events in `offer`):** these run only after `send` returns nil and only when `len(kept) > 1`. The single-unit path keeps the event `send` records under its slug, and nothing else calls `offer`.
- **F2 and F3 tests:** both were run against code broken at the site each covers, and both failed for the expected reason (`release_test.go:176` named an extra `[lone]` offer; `module_quiet_test.go:55` caught the batched `[autonomy] draft-offer:` line). The restore left `git diff` empty.
- **Callers:** no signature changed.

Tool calls made: none. I created no throwaway repository.
