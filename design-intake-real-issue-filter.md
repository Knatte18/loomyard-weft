# Real-GitHub test of the intake filter over a pinned lym-test issue

`intake-real-issue-filter` · Task · enhancement, board · running · Code-Burler-Review

## Seen (2026-12-03, intake-github-real-reads)

The tier4 real-GitHub test of issue reads could not exercise `unrecordedOpenIssues`' recorded-issue filter or its trust verdict over a real open issue,
since `Knatte18/lym-test` held no issue, only pull requests.

## The pinned issue

`Knatte18/lym-test` issue #5, "Pinned test issue: intake filter", is open with one comment and is kept open, like PR #2 (opened 2026-12-04 on the operator's word).

## Idea

The test lists issue #5, records it on a hubforge board, sees it filtered out, and checks its verdict against the token's login.
