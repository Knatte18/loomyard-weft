Task: challenge the reviewer's proposals for F1, F2 and F3 as the fixer applied them.

No findings.

- **F1 (test row):** The row failed with `mayClaim` forced to return false. It showed `commit:L1` mapped where the row wants it unmapped, and it passed with the code restored. The expected values are literals, and the row adds a case rather than a new test. No proposal-level breakage found.
- **F2 (narrowed agreement claim):** The new text in `landed.go`, `doc.go` and `summary.md` claims only that the board bound changes no landing over the slug's span. It no longer promises full agreement with the whole listing. The `summary.md` "To check" bullet records the parent-walk-floor divergence. I found no sibling that still claims full agreement.
  - **Out of the proposal's scope:** `report.go:27-28` still says "so that slug's landings match those of a report with no joinSlug". That is the `joinSlug` field doc, and it carries the same unqualified claim the proposal narrowed elsewhere. The review did not name it, so it is not a finding against this fix.
- **F3 (`joinOnly` doc):** "Every mapped landing" matches `assemble`'s behaviour as the review traced it: unmapped landings take `LandingKindUnmapped`.

I made no further tool calls and created no throwaway repositories.
