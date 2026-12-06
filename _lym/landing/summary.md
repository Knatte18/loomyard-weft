# Take a stale account's usage reading from Claude's usage endpoint

An account's usage reading came only from a running session's status line.
An account whose sessions had all ended kept its last reading until a new session ran on it,
so admitting a session or picking an account could rest on a reading hours old.

The Claude engine now takes that reading itself when the stored one is stale.
It sends a request to Claude's account usage endpoint, `GET https://api.anthropic.com/api/oauth/usage`, with the account's own login.

## What changes

- **When.** Every account judgment (`judgeAccounts`, behind admission, the pick order, launch and switch picks and the account views) first refreshes the stale accounts.
  `ReserveAccount` and `ReserveLaunchRoom` refresh their candidates before they take the session ledger's lock,
  so no request runs while the lock is held.
  A reading is stale when none of its windows was read in the last ten minutes.
  A running session's status line reads its account every minute, so an account with a session never goes stale.
- **Login.** The access token comes from `claudeAiOauth.accessToken` in the account's `.credentials.json`,
  in its own config directory, so an account inside a closed area uses that area's login.
  A token due to expire within a minute is skipped, and lym never renews one.
  Renewing would replace the login's refresh token, which could log out the sessions that hold it.
  A darwin login lives in the keychain, so no reading is taken there.
  No error or log line holds the token or the file's content.
- **Once per span, machine-wide.** Before a request, the try is stamped as `self_read_at` in the account's machine-wide usage record, under that record's lock.
  Every hub on the machine then skips that account for the span, whether the request succeeds or fails.
- **Failures.** A request that fails, times out after five seconds, gets a status other than 200 or an answer that does not decode is logged.
  The stored reading then stands, and the judgment goes on as before.
- **Reading.** `five_hour` and `seven_day` are read from their `utilization` and `resets_at`.
  A window the endpoint answers as null, as it answers one not yet started, is left out.
  Each window goes through the same checks the status line's readings get, now one helper, `readWindow`,
  and merges into the stored record by the existing rules.

## Design decisions

- **Weighing the endpoint.** The endpoint is undocumented.
  It is the one Claude Code's own usage view reads, and it needs the `oauth-2025-04-20` beta header.
  The self-taken reading only adds to the status line's readings, and every failure leaves the stored reading as it stands.
  If the endpoint changes, readings go stale as they did before this change, and nothing breaks.
- **No setting to switch it off.** A failure costs at most one logged request per account every ten minutes,
  so a key would add config surface and nothing more.
- **No sample written.** A self-taken reading appends no sample to the account's sample log.
  Rates are measured only from sample pairs that hold an active launch, and a stale account has none.
- **Recordings.** `testdata/usageendpoint/five-hour-not-started.json` is one live answer, taken on 2026-12-06 and cut to its windows' percentages and reset time.
  It showed that a window not yet started comes back as `null`.
  `both-windows.json` is rebuilt in the live window's form, since no account had a started five-hour window when the live answer was taken.
  `source.yaml` beside them gives the source of each.

## Tests

- `TestParseUsageAnswer_RecordedAnswers` runs the reader over every recorded answer, and fails when a recording joins without a row.
- `TestClaude_SelfTakenReading` drives `ReserveAccount` and `AdmitAccount` against a local endpoint that serves a recording.
  It covers a stale reading taken afresh with the right headers, and no request for a fresh reading, a try made within the span,
  a token about to expire or a login with no token.
  It also covers an unreachable endpoint, which leaves the reading and stamps the try.
- `TestUsageEndpoint_Contract`, run by hand, sends one request to the real endpoint with a logged-in account of the machine.
  It compares the read fields of each window with the recordings.
  It ran once against the live endpoint before the recordings were replaced, and failed on the rebuilt not-started answer.
  That failure is what replaced it with the live one.
  It has not been run again since the fix.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
