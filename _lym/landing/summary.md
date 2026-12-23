# landingshed: cut pull-request, description and config tests to risks

The tests of pull requests, change descriptions and config in `internal/landingshed` shrink,
taking about a quarter of the package's test lines with them.
A narrow test or row stays only when it alone guards against lost work, an ungated landing, a wrong push,
removal of a pair in use, or a record or run state written wrong.
Cheap pure tables, parsers and repository guards are exempt and stay.

Changes to wording, message composition, session settings, wake intervals or text sync can now pass the package's tests unseen.

One piece of production code moves, with the same behavior.
`namedConfigKeys` in the new file `confignotice.go` chooses which changed config keys the landing's notice names;
`configChangeNotice` in `finalize.go` held that choice inline.
`TestNamedConfigKeys` is new and covers the choice as a small table,
so the faked landings of `TestFinalize_ConfigChangeNotice` are gone.
`TestFinalize_OverRealHub` still checks the notice over real git.
Production lines grow by 25: the new file needs its own header, imports, signature and comment.
`finalize.go` itself shrinks to 1406 lines, and its entry in `cmd/lym/filelength_test.go` follows.

## Figures for `internal/landingshed`

| | before | after |
|---|---|---|
| production lines | 13688 | 13713 |
| test lines | 11554 | 8615 |
| top-level `Test` functions, `TestMain` included | 88 | 68 |
| git processes started by the package's integration tests | 819 | 819 |

## What is removed with nothing in its place

- the description session's spec and prompt, its reviewer seat, that seat's gate entry
  and the reset of the review record: `describe_test.go` and `describereview_test.go`;
- the draft text of a beam's description and its failed reads, and `TestRecordBeamDescription`;
- the config accessors, a missing config, the optional string keys and most local overrides;
- the notice's wording, its cutting of long values and its line for a file that could not be read;
- `TestWithSection`, and the credit, regression and drift texts in a pull request;
- through `TestFinalize_PullRequest`: missing tokens, message text, edits before the merge,
  the merge-state retries, an empty task branch and a transient failure to read the branch rules;
- through `TestPRReview_Call`: missing tokens, unset and optional seams, and a cancelled context;
- through `TestPRReview_Wait`: wake intervals, pauses, the record watch, text sync, transient failures, logs and pane marks;
- through `TestPRReview_Session`: the session's spec, reuse of a live session, registration, start failures,
  a session that ends during the review, pauses, and stops on a verdict.

The recorded terminal scenario `session-ends` in `internal/testkit/tmuxrec` has no user outside that package any more.
It is left in place.

## What was merged

- `TestPRReview_Session` is one flow in place of a table.
  It checks the session the record names, and that a tree dirtied while the session stops brings the same session back.
- In `TestFinalize_PullRequest`, the row for an open pull request also covers a merge without squash,
  and the row for a closed one also covers a set continue flag.
- `TestPRReview_Wait` and `TestPRReview_ReEntryPastAnEndedReviewGatesTheHeadBeforeAnyPush` now run in parallel.

## What stays, and the risk it guards

- A wrong push or an ungated landing: `TestFinalize_PullRequest`, `TestPRReview_Call`, `TestPRReview_Wait`
  and `TestPRReview_ReEntryPastAnEndedReviewGatesTheHeadBeforeAnyPush`.
  The wait rows also guard uncommitted and hand-pushed work.
- Lost work, and a record written wrong: `TestPRReview_Session`.
- Lost text: `TestDraftBeamDescription` refuses to write over a standing description,
  and `TestReplaceBeamDescription` leaves it standing or puts it back.
- Exempt as cheap tables or repository guards: `TestResolvePullRequest`, `TestReadPullRequestFacts`,
  `TestLoadConfig_TemplateDefaults`, `TestLoadConfig_InvalidKeys`, `TestNamedConfigKeys`
  and `TestToldGeometryInvariant_AllowlistOnly`.

The research reports on stand-ins and on test cuts, with their index, now include this cut.

## To check by hand

- Compare the key list in `confignotice.go` with the one removed from `finalize.go`: the table drives one key of each kind, not every key.
- Compare the `Loosened-Check` trailers and the removals above with the deleted rows.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
