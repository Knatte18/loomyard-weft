# Reply 1

## Fixed

- `internal/loomengine.TestPlanTable/PATTERN.md_is_read_from_the_worktree_root/PATTERN.md_under_the_anchor_path_alone_is_not_read`:
  the case asserted the old behaviour, that a `PATTERN.md` only under the anchor is ignored.
  Reading the anchor first and the worktree root second is the new behaviour, so the case now expects the `## Constraints` directive (`wantDirective: true`).
  The subtest and case names and the failure message were updated to match.
  Committed as `fix: expect PATTERN.md under the anchor to reach the plan prompt`, with a `Loosened-Check` trailer.

## Left

- `internal/landingshed TestToldGeometryInvariant_AllowlistOnly` fails in the `lym gate test --gate darn-write` run.
  The report does not list it, and my edit did not cause it.
  `finalize.go` and `mergerecord.go` in `internal/landingshed` now import `internal/pattern`, which the allowlist in `seam_enforcement_test.go` lacks.
  Two ways to clear it: add `internal/pattern` to the allowlist if the import is intended, or remove the import from the two files.
  Which one is right is a design choice, so I changed neither.
