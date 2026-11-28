# testkit: add ghrec, a recorded GitHub stand-in below pullrequest.Client

Tests that drive GitHub through the scripted `prkit.API` fake bypass `pullrequest.Client` entirely,
so a change to how the client reads GitHub goes unseen.
`internal/testkit/ghrec` is the stand-in the stand-in rules call for:
it sits below the real client, at GitHub's HTTP API, and answers only what was recorded from GitHub.
It follows `internal/testkit/tmuxrec`'s shape.

## What it holds

- `Recording`: the exchanges a scenario made (method, path, query, request body, status, kept headers, response),
  what the client read at each step, and a `Source` naming the command, date and GitHub API version.
- `Recorder`: an `http.RoundTripper` placed under `githubclient`'s authenticated transport.
  It keeps no request header, so no token reaches a recording.
  `Recording()` replaces each bound value with its placeholder.
- `Replay`: an `http.RoundTripper` that answers from one recording.
  Its `Client()` returns the go-github client a test hands `pullrequest.NewWithClient`.
  It binds placeholders such as `{owner}`, `{repo}`, `{number}`, `{base}` and `{head}` to the test's own values.
  A change (any non-GET request) takes the first match from the replay's place on; a read repeats the latest answer since the last change.
  A request it holds no answer to fails, naming the request, and is listed by `Unanswered()`.
  `Remaining()` lists recorded changes no request asked for.

Design decisions:

- A bound value shorter than six bytes, such as a pull request number, is replaced only where it is a whole path segment.
  Replacing it everywhere would corrupt answers where the digits occur by chance.
- Request bodies match as decoded JSON, so key order and whitespace do not matter.
- Recordings are embedded from `testdata`.
  `testdata/README.md` keeps the embed pattern valid while no recording exists yet.
- The replay client is built with `github.NewClient` and carries no credentials, since it reaches no server.
  Recording goes through `githubclient.NewWithBaseURL`, so the real auth path is what gets recorded.

## Tests

- `TestRecordings_Replay` (tier0) replays every embedded recording over its scenario through a real `pullrequest.Client`.
  It compares the client's readings with the recorded ones, and fails on any unanswered request or unasked change.
- `TestRecorderAndReplay_BindTheTestsOwnValues` (tier0) records opaque exchanges, then saves and loads the recording.
  It replays with other bound values and pins placeholding, binding, read repetition, change order, body matching and refusals.
- `TestRecordings_RealGitHub` (tier3, run by hand only) drives each scenario against a real pull request
  named by `-ghrec.repo`, `-ghrec.pr` and `-ghrec.base`, and compares readings with the recording.
  With `-ghrec.write <dir>` it writes the recordings again.
  The one scenario, `pull-request-edit`, reads the base's rules and the pull request's status.
  It then sets a scenario title and body, reads the status again and sets the original text back.

## Not in this change

The kit ships with no recording, because making one edits a real pull request on GitHub,
and that needs a repository the operator names.
Until a recording exists, `internal/loomcli/prreview_mail_integration_test.go` stays on `prkit.API`.
Moving it onto the replay is the follow-up.

To record, the operator picks a repository and an open pull request whose title and body the test may set and restore, then runs:

```
lym gate test --tier 3 ./internal/testkit/ghrec -- -run TestRecordings_RealGitHub -ghrec.repo <owner>/<repo> -ghrec.pr <number> -ghrec.base <base> -ghrec.write testdata
```

The test runs in the package directory, so `testdata` is `internal/testkit/ghrec/testdata`.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
