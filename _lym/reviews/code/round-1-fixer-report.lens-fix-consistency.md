Task: check the F1–F3 change set for twins left stale and for disagreement with its surroundings.

**Findings**

1. **LOW**: `internal/reportengine/report.go:27-28`, the `Options.joinSlug` doc.
   - Summary: it still claims full agreement, the same unqualified claim F2 narrowed in `landed.go:67-68`, `doc.go` and the change description.
   - Evidence: it reads "so that slug's landings match those of a report with no joinSlug". After F2 the other three places say the bound changes no landing over the slug's span. The same fixed bound (the parent walk's floor) can still make a one-slug listing differ from the whole listing, and the To check bullet added to `summary.md` says so.
   - Suggested change: make `report.go` say the same as the others, for example "so the bound changes none of that slug's landings over its span".

2. **LOW**: `_lym/landing/summary.md`, the "Tests" section.
   - Summary: it says "`TestListLanded` gains one case", but F1 added a second row.
   - Evidence: F1's row, "stays unmapped when another slug's window also claims its landing", sits in `landed_test.go` beside the existing `joinSlug` row.
   - Suggested change: describe both rows, or say "gains cases" without a tally.

The `summary.md` line 30, "maps every window as before", still agrees with the other text.

**Calls made**
1. `grep` over `internal/reportengine/*.go` (non-test) and `_lym/landing/summary.md` for leftover agreement claims. My context did not show `report.go:28` after the edit, nor whether other doc comments repeat the claim.

No throwaway repositories were created.
