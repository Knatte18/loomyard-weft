# Renew a tented session token before it expires

`tented-token-renew-ahead` · Task · enhancement, shuttle, claude · draft

## Seen

A tented session that renews its token in memory but cannot save it may already have rotated the refresh token stored in `.credentials.json`.
Then only an operator `/login` recovers the account.
The tented-token-expiry-restart run renews only after an authentication failure (decision by parent, 2026-12-11).

That run renews an expired login by running Claude Code from the process that waits on the run.
When that process runs inside a tent, as a loom-driven producer run does, the renewal cannot store a token,
so such a run gets only the detection and the one notice naming `lym claude login` (ruling by parent, 2026-12-11).

## Idea

- When a tented session token is within about 15 minutes of `expiresAt` and the session is idle,
  lym renews it outside the tent through Claude Code and resumes the session, as the tenting-switch restart does.
- A process outside every tent, such as the hub dobby, runs the renewal for a run whose waiting process is tented,
  both for the ahead-of-expiry renewal and for the renewal after an authentication failure.
