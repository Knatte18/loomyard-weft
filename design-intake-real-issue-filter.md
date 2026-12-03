# Real-GitHub test of the intake filter over a pinned lym-test issue

`intake-real-issue-filter` · Note · enhancement, board

## Seen (2026-12-03, intake-github-real-reads)

`Knatte18/lym-test` holds no issue, only pull requests, so the tier4 real-GitHub test of issue reads cannot exercise `unrecordedOpenIssues`' recorded-issue filter or its trust verdict over a real open issue.

## Idea

The operator opens one pinned open issue on `Knatte18/lym-test`, with one comment, kept open like PR #2.
The test then lists it, records it on a hubforge board, sees it filtered out, and checks its verdict against the token's login.
