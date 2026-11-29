# Record the first ghrec scenario and move the PR-Review mail test onto it

`internal/testkit/ghrec` had no recording, so its replay test ran no subtest,
its real-GitHub test had never run, and the PR-Review mail test still drove the scripted `prkit.API` fake.

## What changes

- **`testdata/pull-request-edit.json`**: the first recording.
  `TestRecordings_RealGitHub` recorded it once, in write mode, against a throwaway pull request on the sandbox repository `Knatte18/lym-test`.
  The run read the base branch's rules and the pull request's status,
  set the scenario's text, read the status again, and set the pull request's own text back.
  Afterwards the pull request was closed and its branch deleted.
  Write mode saves a recording only if it replays, so `TestRecordings_Replay` now replays it over a real `pullrequest.Client`.
- **`internal/loomcli/prreview_mail_integration_test.go`**: the test no longer uses `prkit.API`.
  It builds `pullrequest.NewWithClient` over a `ghrec.Replay` of that recording.
  The replay is bound to the test's pull request, `acme/widgets#7` into the fixture parent.
  The pull request is open at the record's gated head with earlier text,
  and holds the change description's title and body once the row sets them.
  So the row's entry edit matches the recorded change, and later polls read the edited status, which needs no further edit.
  The test fails on any request the recording holds no answer to.
- **`internal/testkit/ghrec/recordings_test.go`**: three new tests cover what was left to check by hand.
  - `TestRecorder_DropsA401OnlyWhenTheSameRequestFollows`: a retried 401 is dropped.
    A 401 followed by another request, or by nothing, is kept.
  - `TestReplay_FailsWithTheTextTheClientReadWhenRecorded`: a transport failure and a failed read of an answer body are recorded as the bare cause.
    The replay fails with the text the client read when recorded, with the API root bound to the replay's.
  - `TestRecorderAndReplay_KeepTheHeadersGoGithubReads`: a 301's `Location` and the rate-limit, `Retry-After` and `X-GitHub-OTP` headers are kept.
    Over the replay, go-github follows the redirect and reads the rate from them.
- `docs/research/no-fake-other-modules/loom-landing.md` marks the mail test as done on the `prkit` row.

## Design decisions

- The mail test binds `{head}` to the record's gated head, so the PR-Review row sees no commit pushed by hand and pushes nothing at entry.
  This matches the old fake, which reported no head.
- The recording's short values (`main` and the number `4`) stay literal in answer bodies, and none sits in a `Link` header.
  This follows the kit's rule for values under six bytes; the client reads none of them.
- GitHub's own URI template `compare/{base}...{head}` in the answers holds two of the kit's placeholder names.
  A replay binds them like any other placeholder.
  No client reads that field, so nothing changes for a test.
- The recording holds GitHub's answer bodies for a public sandbox repository: ids, avatar URLs and the repository's description.
  It holds no credential or other secret.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
