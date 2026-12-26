## Goal

```markdown
`docs/research` holds about 54 MB in tracked files, and 43 MB of it is 297 `.tsv` tables, measured on 2026-12-26.
The reports, all `.md` files, are about 7 MB.
The tables are raw data from studies whose outcome is already in their reports.
They take space in every worktree and fill text searches:
`umbrella-groundwork`, the name of one old task, gives 278 hits, nearly all in such tables.

An example is `docs/research/burler/review-setup-audit-2026-10-28`.
Its `report.md` reads `status: acted-on` and other documents link to it;
its eight tables and the scripts that made them are used by nothing outside the folder.

The operator approved both parts on 2026-12-26.

## Clean up what is there

- Keep every report.
- Delete the tables, other raw data and one-off scripts of each study whose report reads `acted-on`, `declined` or `superseded`.
- For a study that reads `open`, delete them too unless its open question needs them.
- Before a file goes, check that no code, test, tool or other report needs it.
  Known uses: the exception lists in `cmd/lym/hermeticenv_test.go`, `internal/fslink/linkcalls_enforcement_test.go`
  and `internal/lymcwd/enforcement_test.go` name probe programs, so an entry goes with its program;
  `internal/retroengine` reads the report directories under `docs/research/retro`.
- Where a report points at a deleted file, change the text so that it stands alone:
  put in the few figures it needs, and name the commit that last held the data.

The largest folders are `loom/darn-writer-anatomy-2026-11-08`, `speed/run-slowness-causes-2026-11-06`
and the `turns/` studies.
Git's history keeps the files, so the repository's history does not shrink; the worktrees and the searches do.

## Keep it from growing again

- A study commits its report with the figures the report needs, and no raw data, extracted tables or one-off scripts.
- The rule goes into the text the writer gets, `contracts/stencils/darn/darn-fragment-report.md`, so it holds in every lym repository.
- Raw data a study needs while it runs stays in the run's scratch files.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - operator-run-program-under-scratch-build-ban (class design, severity MEDIUM, open in rounds 1)
  - reading-block-v2-text-lost (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
