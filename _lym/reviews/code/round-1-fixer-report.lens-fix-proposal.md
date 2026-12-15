```yaml
lens: fix-proposal
outcome: reported
```

- **F1 (`tentrecords.go`): no findings.**
  - All four callers, `recordsgit.go` (both `commitWeftLocked` branches and `CommitEmptyWithTrailers`) and `commitweftpaths.go`, only run the in-process commit under `if !routed`, then return a non-nil `err`.
  - The returned resolve error contains no "did not match any files" text, so `commitWeftLocked` returns it rather than falling into `nothingStaged()`.

- **F3 (`decidegit.go`, `hostgitrequest.go`): no findings.**
  - The stage wording is unchanged.
  - A records commit now gets its own refusal and a "run the lym verb again" retry text.

- **F4 (`PATTERN-tent-git-writes.md`) and F5 (`docs/overview.md`): no findings.**

- **LOW: F6 (`_lym/landing/summary.md`, What changes list).** The fixed sentence reads `PATTERN-strand-broker, its background and its PATTERN.md entry name the new operation.`
  - `PATTERN-strand-broker` and "its background" are one file. The `PATTERN.md` entry labels `pattern/PATTERN-strand-broker.md` as `[background](pattern/PATTERN-strand-broker.md)`.
  - The diff against the merge base touches only `PATTERN.md` and `pattern/PATTERN-strand-broker.md` among the strand-broker files, so "its background" names no separate third thing.
  - This follows the review's proposed text, but it overstates the change set again, now as a duplicate item.
  - A sentence matching the diff would read: `the PATTERN-strand-broker background and its PATTERN.md entry name the new operation.`

No throwaway repositories created.

Tool calls:
1. Read `recordsgit.go` and `commitweftpaths.go` around the `commitOwnRecordsOnHost` call sites, plus the PATTERN diff stat. My context held only the call-site lines, not how callers use `routed` and `err`.
2. Read the diff of `PATTERN.md` and `pattern/PATTERN-strand-broker.md`, to see what "its background" could refer to in F6.
