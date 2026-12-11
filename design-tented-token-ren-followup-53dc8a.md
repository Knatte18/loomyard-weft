# Verify claude auth status renews a token 15 minutes before expiry

`tented-token-ren-followup-53dc8a` · Note · enhancement, shuttle, claude

Depends on: [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md)

The renewal ahead of expiry, in internal/shuttleengine/loginrestart.go and internal/dobbyengine/logins.go (loginRenewAhead, 15 minutes), runs `claude auth status` on the account's config directory and judges by the credentials file afterwards.
Nothing shows that Claude Code replaces an access token that is still valid but expires within 15 minutes.
On a real account whose token is within 15 minutes of claudeAiOauth.expiresAt, run the command and check whether .credentials.json then holds a new token.
If it does not, find the margin Claude Code honours and set loginRenewAhead in both files to fit inside it.
The run's ruling left this open because every test uses a stand-in for Claude Code, and no run agent can use a live account.

The arbiter of run tented-token-renew-ahead left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Keep loginRenewAhead at the 15 minutes the board entry names, and accept that Claude Code's refresh margin for `claude auth status` is unverified; the summary keeps it under To check by hand, and the fixer changes no code for it.
