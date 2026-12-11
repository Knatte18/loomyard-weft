# Renew a tented session token before it expires

`tented-token-renew-ahead` · Note · enhancement, shuttle, claude

Depends on: [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md)

## Seen

A tented session that renews its token in memory but cannot save it may already have rotated the refresh token stored in `.credentials.json`.
Then only an operator `/login` recovers the account.
The tented-token-expiry-restart run renews only after an authentication failure (decision by parent, 2026-12-11).

## Idea

When a tented session token is within about 15 minutes of `expiresAt` and the session is idle,
lym renews it outside the tent through Claude Code and resumes the session, as the tenting-switch restart does.
