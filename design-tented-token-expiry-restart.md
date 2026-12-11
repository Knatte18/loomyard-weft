# Restart a tented session whose Claude token expired, renewing the login outside the tent

`tented-token-expiry-restart` · Task · enhancement, shuttle, claude

Depends on: [`tenter-placeholders-state-probe`](design-tenter-placeholders-state-probe.md), [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md)

A Claude session outlives its access token.
lym never renews a token, since only Claude Code renews it (`internal/shuttleengine/claudeengine/selfreading.go`),
and since e6a21ef9b a launch is refused when its tent can write the account's `.credentials.json`.
A tented session therefore cannot store a renewed token, and nothing in lym handles the expiry.

## Idea

Detect a tented session whose token expired or whose renewal failed,
renew the login outside the tent, and restart the session with its conversation resumed,
the way the tenting switch restart does (`internal/shuttleengine/tentingrestart.go`).
A session that is not tented keeps renewing its own token as today.
