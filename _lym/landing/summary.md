# Delete finished studies' raw data and commit only reports

`docs/research` goes from 55.5 MB in 1,871 files to 4.1 MB in 280.
The raw tables, transcript extracts, captured prompts and reviews, and one-off scripts beside the reports are gone;
every report stays.
They took space in every worktree and filled text searches.
Git's history keeps the files, so the repository itself does not get smaller.

## The reports

- About 115 reports pointed at a deleted file.
  Each now reads whole by itself, says in words how its figures were measured,
  and names `81f3798b9`, the commit that last held its data.
- Two reports had findings that stood only in a deleted companion file, and now hold them:
  `loom/plan-writer-audit-2026-10-24` (group means and the `relevant.md` coverage)
  and `glyph/glyph-audit-2026-10-17` (the comparison of the three arms and the verdict).
- No row of a result table was dropped.

## The rule for new studies

- The writer's report passage, `contracts/stencils/darn/darn-fragment-report.md`, now says that a study commits its report
  with the figures it needs, and no raw data, extracted tables or one-off scripts.
  A program the operator is to run is handed over by its path under `.scratch/` instead of being committed.
- The retro task text told its writer to keep every generated table beside the report.
  Its scripts now write to `.scratch/retro`, and the report copies the figures it uses.
- The research index states the same rule.

## Design decisions

- Open studies lost their data too, since their reports hold the figures their open questions rest on.
  The one exception is `reed/typing-lag`: its proposed fix is still to be measured, and that needs its test.
- Markdown files that were captured output, such as reviews, judge verdicts, grading keys and token reports, count as raw data.
  Reports the index does not list but other reports build on stay, such as the parts of `no-fake-other-modules`.
- The allowlist entries for the deleted probes are gone from `cmd/lym/hermeticenv_test.go`,
  `internal/fslink/linkcalls_enforcement_test.go` and `internal/lymcwd/enforcement_test.go`.
- The markdown link scan skipped files under a study's `data/` directory.
  No such directory is left, so the exemption and its subtest are removed, and the scan covers every file under `docs/`.
- Nothing checks mechanically that a new study commits no raw data; the rule is held by the instruction and by review.

## Not run

The changed Go packages were vetted, and the links of the changed reports were checked with a script.
The tests of the changed packages were not run while the change was written.

## Merge danger

**Door:** two-way
**Blast radius:** docs
