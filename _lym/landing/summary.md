# Halt a tented run whose login another session renewed

tenter mounts a tented session's Claude login, `<account>/.credentials.json`, read-only.
It ends the start once a process outside it replaces that file.
Claude Code renews its OAuth login by replacing the file, so any unconfined session on the same account ends every tented session on it at the next renewal.
Until now such a run only showed up as an agent that died before it wrote its outputs, with nothing saying why.

This change makes that death name its cause and its way forward.
It does not keep the session alive across the renewal: that needs new tenter behaviour, which this change leaves out.

## What changes

- `internal/tenting` gains `EndedOnReplacedPath`.
  It reports whether a captured pane holds tenter's line ending a start because a process outside it replaced, removed or renamed a given read-only path.
  A pane wraps that long line over several rows, so the match ignores white space.
- `internal/shuttleengine` gains the optional engine capability `LoginFileReader`, the death cause `DeathCauseLoginReplaced` and the error `ErrAgentDiedOnLoginReplaced`.
  When a run dies outside its own Stop, `deathCause` captures the pane of a session the record reads as tented.
  If tenter's end line names the run's login file, as given or with its links resolved, `Result.DeathCause` is `login-replaced`.
  That cause wins over an API-error stall, since a renewal elsewhere can fail the session's login before tenter ends it.
  The API-error reading that `finalize` did inline moved into the same helper unchanged.
- `claudeengine` implements `LoginFile`: the `.credentials.json` of the config directory the run's account record names.
- The seat-table producer's `diedError` wraps `ErrAgentDiedOnLoginReplaced` beside `ErrAgentDied` for that cause.
  The step's error, which is the halt reason, then reads that another session on the same account renewed the login the session holds read-only.
  It names `lym loom resume` as the way forward, which starts a fresh session on the renewed login.
  The error is not transient, so nothing retries or resumes the run on its own.

## Design decisions

- The tented-session policy is unchanged and tenter stays at v0.7.0.
  In that version the Anthropic route only checks the session's own `Authorization` against the login file.
  The one route option that sets a header reads its file once at start, so the session has to hold the real token.
  tenter also refuses a start whose writable account directory covers that token file without a read-only entry.
  The repository's policy must also stay identical to tenter's own copy at the required version.
- The death is read from the pane tenter leaves behind, since tenter reports the cause only in that line and its exit status.
  A brokered run cannot capture its pane, so its death keeps no cause.
- The halt is an engine-level error, as every other agent death is, not a new Stuck cause.
  So the settlement table and the stop classes are untouched.

## Tests

- `TestRun_Wait_Classification` gains two rows.
  In the first, a tented session's dead pane wraps tenter's end line naming the login file, and the run reports `login-replaced`.
  In the second, the line names another read-only path and the run reports no cause.
- The multi-LLM outcome table gains a row checking that a `login-replaced` death names the renewal and the resume way forward, and still wraps `ErrAgentDied`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
