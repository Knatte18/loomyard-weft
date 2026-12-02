# Land pushes the landed tip to origin before its deploy

`land-deploy-waits-for-push` · Note · bug, batten, landing, deploy

## Seen (2026-12-02)

`gate-filter-report-fixes` landed 8eae748d0 on the prime's `main`, and its batten Land row ran the deploy at 08:57 UTC.
The deploy refused: "HEAD 8eae748d0 is not on origin/main; push it to main before deploying to production".
The landing pusher (`lym loom pusher --landing`) was running, started about ten minutes before, but had not pushed:
it was waiting out its interval.
The orch ran `lym loom pusher --worktree <prime> --landing --push-now`, origin took the commit at once,
and `lym batten run gate-filter-report-fixes` resumed Land.

## Idea

- Land marks the landing target push-now before its deploy, and waits for origin's `main` to hold the landed tip,
  up to a bound, before it runs the deploy.
- A deploy refused only because the tip is not yet on origin retries after the push, rather than halting the run for the orch.
