# claudeengine: take a stale account's usage reading from the endpoint

An account's usage was read only from a running session's status line.
An account whose sessions had all ended kept its last reading until a new session ran on it,
so an admission, a pick or an account view could rest on a reading hours old.

Now, before each of those judgments, `claudeengine` takes a reading itself for every candidate account whose stored reading is stale.
The reading comes from `GET https://api.anthropic.com/api/oauth/usage`, with the access token in the account's own `.credentials.json`.
It covers `ReserveAccount`, `ReserveLaunchRoom`, the row settlement (`writeSettledRow`), `launchConfigDir` and `judgeAccounts`.
The new code is in `selfreading.go`; `docs/reference/claude-accounts.md` and `doc.go` describe the behaviour.

## Design decisions

- **Stale** means no window of the account's machine-wide usage record was read in the last ten minutes,
  and no hub tried a reading in them.
  A running session's status line reads each minute, so only an account with no session goes stale.
- **At most one try per account per ten minutes across the machine's hubs.**
  The try is stamped in the new `SelfReadAt` field of the usage record under the record's lock, before the request goes out.
  A failed try is therefore not retried within the span, and a record a status line or another hub refreshed meanwhile is left alone.
- **The token is never renewed.**
  A renewal would rotate the login's refresh token under the sessions that hold it.
  A token within a minute of its expiry is skipped, and a login with no recorded expiry is used unchecked.
  On darwin the login is in the keychain, which lym does not read, so such an account gives no token.
- **Every failure leaves the stored reading standing.**
  A missing or unreadable login, a refused or timed-out request (five seconds), a status other than 200,
  and an undecodable answer are logged, and the judgment goes on from the stored record.
  The answer is capped at 64 KiB, and no error carries the credentials file's content.
- **Requests run at once, outside the locks.**
  The candidates' requests are sent in parallel.
  A reservation takes its readings before it holds the session ledger's lock, and the row settlement before the account file's lock.
  `pickRow` judges from the stored readings alone (`judgeStoredAccounts`), so no request runs under a lock.
- **The status line's range checks are shared.**
  `readWindow` now holds the check that a percentage is within 0 to 100 and a reset is no further ahead than the window's length;
  `parseStatusLine` and the new `parseUsageAnswer` both use it.
  A window the endpoint holds as null, as a five-hour window not yet started, is dropped like one that lacks a value.
- **A new external boundary.**
  The endpoint and the credentials file's `claudeAiOauth` shape are Claude Code internals with no stability promise.
  The recorded answer under `testdata/usageendpoint` and the contract test pin the fields lym reads.
  The `usageEndpoint` field on `Claude` replaces the URL for tests.

## To check by hand

- `TestUsageEndpoint_Contract` is run by hand only, since it spends a real Claude login.
  It ran once against the live endpoint to record `testdata/usageendpoint/five-hour-not-started.json`.
  No run has compared a later live answer with that recording.
  Run it on a machine with a registered account whose login holds an unexpired access token.
  It compares the live answer with the recorded one, and checks each registered login's credentials file for the shape lym reads.
- Confirm on a real stale account that an admission takes a fresh reading.
  No such run was made.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine

A revert undoes the change: the new `SelfReadAt` field is ignored by a binary that does not know it.
Every Claude launch that reserves an account or room, and every account view, now makes a network call when a reading is stale.
A hung request delays the judgment by at most five seconds, as the requests run in parallel.
A change in the endpoint or the credentials shape fails no launch; it returns the stale-reading behaviour, and only the log shows it.
The access token is sent only to the usage endpoint.
