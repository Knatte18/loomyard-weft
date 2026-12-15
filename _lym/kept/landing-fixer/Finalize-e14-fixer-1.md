verdict: fixed

## Parent changes

## Fixes

## Notes

TestReview_RealGitHub (internal/prreview, tier 4) failed because pull request #2 on Knatte18/lym-test had been closed and its branch dummy-r2-greet deleted, outside the code.
The orch restored the branch at 536f1b90ad1a and reopened the pull request, and ruled that no code change be made.
The tier-4 gate re-run of TestReview_RealGitHub passed; no commit was needed and the working tree is clean.
