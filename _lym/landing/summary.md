# testkit: add ghrec, a recorded GitHub stand-in for pullrequest.Client

The tree had no recorded GitHub stand-in to drive `pullrequest.Client` over,
so the PR-Review mail test had to use the fake `prkit.API`, whose stand-in inventory verdict is "goes".
This adds `internal/testkit/ghrec`, a stand-in below `pullrequest.Client` in the manner of `tmuxrec`.

**No recording is committed yet, and the PR-Review mail test stays on `prkit.API`.**
Moving it is a later step that needs recordings.

## What is added

- `Recorder` sits below `githubclient`'s authenticated transport and keeps the exchanges, with no request header.
  It drops a 401 answer that the same request follows at once, since the authenticating client retried it.
- `Replay` is an `http.RoundTripper` that answers from one recording.
  `Replay.Client()` returns the go-github client to hand to `pullrequest.NewWithClient`.
- One scenario, `pull-request-edit`: it reads the base branch's rules and the pull request's status,
  sets a scenario title and body, reads the status again, and restores the original text.
- A tier0 test replays every embedded recording, and further tier0 tests pin recording and replay with opaque answers.
- A tier3 test drives the scenario against a real pull request, and compares with the recording or writes it again.

Outside the package, `docs/overview.md` lists it,
and the `internal/pullrequest` package doc no longer says tests point `NewWithClient` at an `httptest` server.

## Design decisions

- A recording holds the bound values as placeholders: owner, repo, number, base, head commit, title and body.
  A value shorter than six bytes is replaced only in request paths, whole query values (not the number),
  path references in error texts and kept headers, and `#<number>` in those.
  Elsewhere it stays literal.
- A change is answered only in recorded order.
  A read may be answered again, or out of order, between two changes.
  A request with no recorded answer fails.
- The tier3 test compares each step's name, whether it failed and its value, never an error text.
- With `-ghrec.write` it saves nothing when a step failed or the new recording does not replay.

## Recording step, for the operator

Pick a repository you allow the test to edit, and an open pull request in it.
Its title and body must each be six bytes or longer and must not be the scenario's text.
The test sets both and then restores them; a killed or timed-out run can leave the scenario's text behind.
Then run:

```sh
lym gate test --tier 3 ./internal/testkit/ghrec -- -run TestRecordings_RealGitHub \
  -ghrec.repo <owner>/<repo> -ghrec.pr <number> -ghrec.base <base> -ghrec.write testdata
```

A recording holds GitHub's answer bodies, so read it before committing it.

## To check by hand

The tier3 test has never run, so its drive, restore, compare and write paths are unexercised,
and nothing has called GitHub.
The scenario has never run over a `pullrequest.Client`: the tier0 replay has no recording to run it on.

- **Tier0 replay runs no subtest** (`recordings_test.go`, `TestRecordings_Replay`):
  `testdata` holds no recording, so the test passes without replaying anything.
- **Recorded transport failure** (`ghrec.go`, `Replay.RoundTrip`):
  check that it replays with the same error text the client saw over GitHub; only an opaque tier0 row pins this.
- **Recorder and replay coverage** (`recordings_test.go`):
  no row covers the dropped 401 answer, a failed read of an answer body, the kept redirect, rate-limit and OTP headers,
  an owner equal to the repo, or a base branch with a slash.
- **Short values and the `Link` header** (`record.go`, `Recorder.Recording`):
  check a new recording for short owner, repo, base or number values left literal, including in `Link` headers.
- **Write mode on a failed run** (`recordings_realgithub_test.go`):
  check that a failed step, a failed restore included, leaves no file written.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
