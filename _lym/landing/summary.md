# Record the first ghrec scenario and move the PR-Review mail test onto it

`internal/testkit/ghrec` had no recording, so its replay test ran no subtest,
its real-GitHub test had never run, and the PR-Review mail test still drove the scripted `prkit.API` fake.

## What changes

- **`internal/testkit/ghrec/testdata/pull-request-edit.json`**: the first recording,
  taken from a throwaway pull request on a public sandbox repository.
  It reads the base branch's rules and the pull request's status, sets the scenario's text,
  reads the status again, and sets the pull request's own text back.
  `TestRecordings_Replay` now replays it over a real `pullrequest.Client`.
- **`internal/loomcli/prreview_mail_integration_test.go`**: the test no longer uses `prkit.API`.
  It builds `pullrequest.NewWithClient` over a `ghrec.Replay` of that recording,
  bound to the test's pull request, `acme/widgets#7` into the fixture parent.
  The pull request is open at the record's gated head with earlier text,
  and holds the change description's title and body once the row sets them.
  The test fails on any request the recording holds no answer to.
- **`internal/testkit/ghrec/recordings_test.go`**: new tests cover behaviour that had only been left to check by hand.
  - A 401 is dropped when the same request follows it, and kept when another request or nothing follows.
  - A failed read of an answer body is recorded as the bare cause,
    and replays with the text the client read when recorded, naming the replayed request's URL.
  - A 301's `Location` and the rate-limit, `Retry-After` and `X-GitHub-OTP` headers are kept.
    Over the replay, go-github follows the redirect and reads the rate.
  - The replayed text of a transport failure needs no new test:
    `TestRecorderAndReplay_BindTheTestsOwnValues` already compares it whole.
- **`docs/research/no-fake-other-modules/loom-landing.md`**: the `prkit` row notes that the mail test is done.

## Design decisions

- The mail test binds `{head}` to the record's gated head,
  so the PR-Review row sees no commit pushed by hand.
- The pull request number `4` stays literal in answer bodies, and the base branch `main` in some of their fields.
  The kit leaves values under six bytes unbound there.
- GitHub's URI template `compare/{base}...{head}` in the answers holds two of the kit's placeholder names,
  so a replay binds them like any other placeholder.
- The recording keeps GitHub's answer bodies for the sandbox repository, such as ids, avatar URLs and its description.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
