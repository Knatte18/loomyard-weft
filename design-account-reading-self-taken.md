# lym takes an account usage reading itself when admission needs a fresh one

`account-reading-self-taken` · Task · enhancement, claude, shuttle · running · Code-Burler-Review

## Seen (stale-5h-reading-caps-account, 2026-12-06)

lym reads an account's usage only from a running session's status line payload.
An account whose sessions have all ended keeps its last reading until a new session runs on it,
so admission can rest on a reading hours old.

## Idea

lym takes an account's usage reading itself when admission needs a fresh one,
through Claude's account usage endpoint with the account's own login.
This is a new external boundary: weigh the endpoint's stability and how the login is reached before building it.
