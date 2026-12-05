verdict: fixed

## Parent changes

## Fixes

No commit was needed.
`TestReview_RealGitHub` failed only because DNS was down when it ran:
`git ls-remote` returned `Could not resolve host: github.com`.
The task branch does not touch `internal/prreview`.
With DNS back, `lym gate test --tier 4 ./internal/prreview -- -run '^TestReview_RealGitHub$'` passed at HEAD `058e7fff3` (1 passed, 0 failed, 0 skipped).
