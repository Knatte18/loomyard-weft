# Record the first ghrec GitHub scenario and move the PR-Review mail test onto it

`ghrec-first-recording` · Note · enhancement, testkit, landing

## Seen

`pr-review-github-recorded` (9cf62a05e) landed `internal/testkit/ghrec`, a recorded GitHub stand-in below `pullrequest.Client`, with no recording committed.
So the tier0 replay test runs no subtest, the tier3 test has never run, and the PR-Review mail test still drives the fake `prkit.API`.

## Idea

1. The operator records the `pull-request-edit` scenario by hand (no run edits a real pull request):
   pick a repository the test may edit and an open pull request in it, whose title and body are each six bytes or longer and are not the scenario's text, then run

   ```sh
   lym gate test --tier 3 ./internal/testkit/ghrec -- -run TestRecordings_RealGitHub \
     -ghrec.repo <owner>/<repo> -ghrec.pr <number> -ghrec.base <base> -ghrec.write testdata
   ```

   The test sets the title and body and restores them; a killed run can leave the scenario's text behind.
   Read the recording before committing it, since it holds GitHub's answer bodies.
2. A task then moves the PR-Review mail test from `prkit.API` onto `ghrec.Replay`,
   and covers the gaps the landing listed for checking by hand: the replayed transport failure text,
   the dropped 401 answer, a failed body read, and the kept redirect, rate-limit and OTP headers.
