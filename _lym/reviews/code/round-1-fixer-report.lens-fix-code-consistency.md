```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1/F2 change set.

Unchecked finding sets: none. The F1 search covered the statements of the note slug: `darn-fragment-report.md`, `docs/overview.md`, `doc.go`, the `spec.go` comments and `spec_test.go`. The stencil and overview passages do not describe how the slug is built, so they still agree. F2 names a single cut site.

**LOW: `internal/darnengine/spec_test.go`, the two long-slug rows of `TestDarnSpec`: no test now exercises the trailing-hyphen trim.**
- With the hash tail, `room` is 15, so `measure-gate-time-per-package-ab` and `-cd` both cut to `measure-gate-ti`, which ends in no hyphen. Removing `strings.TrimRight` in `followupNoteSlug` leaves every row passing.
- Before this fix, the long-slug row pinned the trim. It was named "with no doubled hyphen" and expected `measure-gate-time-per-decisions`.
- The behaviour is still claimed in the `followupNoteSlug` doc comment ("with no trailing hyphen") and in `_lym/landing/summary.md` ("trims any trailing hyphen").
- The review's fix chose this input, noting "no hyphen to trim", and did not replace the lost coverage.
- A `longSlug` pair with a hyphen at byte 15 would restore it without adding a row.
- The dropped coverage may also call for a `Loosened-Check:` trailer on commit `907be7a3b` or a later one.

Tool calls:
1. Grep for other statements of the slug rule across `.go`, `.md` and `.yaml`; my context did not show sites outside `internal/darnengine`.
2. Read the passage around the follow-up note in `docs/overview.md` and `darn-fragment-report.md`; my context held neither file.

I created no throwaway repositories.
