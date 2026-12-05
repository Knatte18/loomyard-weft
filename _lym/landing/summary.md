# Admit a Claude launch only when its expected session fits the window

An agent admitted late in a five-hour or weekly window could meet the usage limit partway through its work and stop mid-row.
Account admission judged a fresh launch by the account's forecast burn over `claude.pacing.horizon` alone, not by how long the session about to start runs.
A launch now also needs room on an account for the session's expected duration.

## What changes

- Each agent session of a run that ends done adds its span to a session history, keyed by the run's recipe and profile, the row and the session's role.
  The history is `session-history.json` under the usage directory of the hub's board-level `.lym`.
  It keeps the ten newest spans per key and is a cache: a fresh machine starts without it, and an undecodable file is removed and started anew.
- A launch's expected session time is the median span of its key.
  With fewer than three spans it is unknown, and the launch is judged by today's forecast alone.
- With a known time, each window of an account is forecast to the earlier of the session's end and the window's reset, with the session's rate added to the burn.
  The five-hour window may reach at most `claude.pacing.five_hour_target`, the seven-day window at most its limit.
- An account that admits by the horizon forecast but lacks that room is passed over for one that has it.
  With no such account the launch waits for room, as a refused launch does today.
- A window the session alone would take past its bound over the shorter of its expected time and the window's length is left out of the check.
  No account could ever have room in it, so the launch would otherwise wait for ever; the horizon forecast alone judges that window.
- The first launch of a run dobby started no longer skips the wait when its expected time is known.
  It is judged afresh: a refusal keeps dobby's reservation and the launch waits, an admission replaces it.
  With an unknown time it takes the reservation as before.

Worked example, from `docs/reference/claude-accounts.md`:
at 50 % used with four hours to the five-hour reset, 8 points an hour per session and one session running,
a session expected to run four hours forecasts 114 % and waits, though the one-hour forecast admits it at 66 %.

## Design notes

- `shuttleengine.LaunchRoomKeeper.ReserveLaunchRoom` takes the expected time as a second argument; zero means unknown.
  `Runner.SetLaunchEstimate` supplies it, asked once per launch attempt and handed to every ask.
  A nil estimate leaves every launch unknown.
- `shedadapters.UsageRecorder` takes the history path and adds the span at session end;
  `shedadapters.LaunchEstimator` reads the history.
  Both are wired in `battencli` and `loomcli`, and in `gatecli`'s card fixer.
- Only a session that ended done adds a span; a stopped or early-ended session says nothing of how long its work runs.
- `hubgeom.UsageHistoryPath` names the file, and `lymdirs.UsageDirName` the directory.
- The seven-day forecast over the horizon still refuses no session; the new limit applies only to a launch with a known time.
- `docs/reference/claude-accounts.md`, the `claude` config template and `pattern/PATTERN-lym-files.md` are updated.

## To check by hand

- No before and after measurement of how often runs stop at a limit was taken; the behaviour is covered by unit tests, not a live account.
- Run a launch against a real account late in a window with a history of at least three sessions for its row, and confirm it waits in the account block of `lym batten overview`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

A wrong estimate holds back only the fresh launches of the one row, role, recipe and profile it is keyed to, until the window resets.
The history is machine-local, and removing `session-history.json` returns every launch to today's forecast.
