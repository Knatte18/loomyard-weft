# Record the first ghrec GitHub scenario and move the PR-Review mail test onto it

`ghrec-first-recording` · Task · enhancement, testkit, landing · running · Code-Burler-Review

## Seen

`pr-review-github-recorded` (9cf62a05e) landed `internal/testkit/ghrec`, a recorded GitHub stand-in below `pullrequest.Client`, with no recording committed.
So the tier0 replay test runs no subtest, the tier3 test has never run, and the PR-Review mail test still drives the fake `prkit.API`.

## Change

1. Record the `pull-request-edit` scenario against the sandbox repository `Knatte18/lym-test` (the lyt test hub's repository, made for such trials; operator, 2026-11-29):
   - with `gh`, push a throwaway branch to `Knatte18/lym-test` and open a pull request from it whose title and body are each six bytes or longer and are not the scenario's text;
   - run `lym gate test --tier 3 ./internal/testkit/ghrec -- -run TestRecordings_RealGitHub -ghrec.repo Knatte18/lym-test -ghrec.pr <number> -ghrec.base <base> -ghrec.write testdata`;
   - read the recording before committing it, since it holds GitHub's answer bodies, and strip anything secret;
   - close the pull request and delete the throwaway branch afterwards.
2. Move the PR-Review mail test from `prkit.API` onto `ghrec.Replay`,
   and cover the gaps the landing listed for checking by hand: the replayed transport failure text,
   the dropped 401 answer, a failed body read, and the kept redirect, rate-limit and OTP headers.

## Bounds

One recording run against `Knatte18/lym-test`, repeated only when it fails; no other repository is touched.
