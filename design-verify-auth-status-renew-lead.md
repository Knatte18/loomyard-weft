# Verify that claude auth status renews a token inside the 15-minute lead

`verify-auth-status-renew-lead` · Note · enhancement, shuttle, dobby, claude

Depends on: [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md)

## Seen

The renew-ahead change has the shuttle and the dobby run `claude auth status` from about 15 minutes before `expiresAt`, retrying every 30 to 60 s.
Nothing shows that the command stores a new access token while the old one is still valid.
If Claude Code refreshes only inside a shorter margin of its own, the renewers spawn the command repeatedly until that margin, and the in-memory refresh hazard of a tented session stays at that moment.

## Idea

On a real account, with a token within 15 minutes of `expiresAt`, run `claude auth status` and check whether `.credentials.json` gets a new `expiresAt`.
If it does not, find the margin it honours and set `loginRenewAhead` in `internal/shuttleengine/loginrestart.go` and `internal/dobbyengine/logins.go` to it.
A `research` task: one account, one probe near expiry, a report of what the command did.