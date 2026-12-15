# Halt with a clear cause when tenter ends a start over a renewed login

A tented agent dies when another session on the same account renews its OAuth login.
Claude Code renews the login by replacing `.credentials.json`, which the agent policy pins read-only,
so tenter ends the start with "a process outside the start replaced, removed or renamed …".
Until now the run saw an anonymous death.

This change makes that death readable and leaves the policy alone:
the run halts with a reason that names the cause and the way forward, `lym loom resume`, which starts a fresh session on the renewed login.
tenter stays at v0.7.0.
It adds no retry loop and no auto-resume.
A start that survives a renewal needs tenter to follow an outside replacement of the file, or a route that reads a refreshing token.
That is tenter's to build, and lym adopts it separately.

## What changes

- `internal/tenting/replacedline.go`: `EndedOnReplacedPath` reads a captured pane for tenter's end line about a given path.
  The match ignores white space, since a pane wraps a long line over several rows.
- `internal/shuttleengine/loginreplaced.go`: a died tented run whose pane holds that line for the session's login file gets
  `Result.DeathCause` set to `DeathCauseLoginReplaced`.
  The new `ErrAgentDiedOnLoginReplaced` carries the reason and the way forward.
  The check runs only for a run recorded as tented, on an engine that implements the new optional `LoginFileReader`.
  The path is matched as named and with its links resolved.
  It takes precedence over an API-error stall, since a renewal elsewhere can fail the session's login before tenter ends the session.
- `internal/shuttleengine/claudeengine/loginrenew.go`: `Claude` implements `LoginFileReader` from the config directory its run record names.
- `internal/shedadapters`: the multi-LLM producer (`diedError`) and the Bouncer judge (`judgeDiedError`, moved to `bouncerdied.go`)
  wrap `ErrAgentDiedOnLoginReplaced` beside `ErrAgentDied`.
  The step halts with the reason instead of a bare death.
- The file-length ratchet in `cmd/lym/filelength_test.go` is lowered for the two files that shrank.

## Design decisions

- The pane line is tenter's own line.
  Only that line names the file.
  The halt reason names the same cause, a login renewed by another session on the account, so lym writes no line of its own to the pane.
- Detection reads the pane, because tenter reports the cause only there.
  A change to tenter's wording makes the cause go unrecognised and the death falls back to a plain death.

## To check by hand

Not run: an end-to-end run on a tented hub whose account login is renewed by a second session mid-run.

- Pane scope: `endedOnLoginReplaced` reads the whole captured pane.
  A tenter line left from an earlier start in the same pane could attribute a later, unrelated death to the login.
  Check that a stale line cannot reach this capture.
- Producer coverage: only the multi-LLM producer and the Bouncer judge wrap the new error.
  Check whether any other step that maps a died result needs it too.
- Text matching: the match is on tenter's wording, built into `replacedPathLine`.
  Check it against the line tenter v0.7.0 prints.

## Merge danger

The radius is one word, so it names the package that owns the new death cause.
A mistake would also reach `internal/shedadapters`, which maps a died run to its step error, and `internal/tenting`, which holds the pane match.
Any reader of `Result.DeathCause` now meets the new value `login-replaced`.

**Door:** two-way
**Blast radius:** shuttleengine
