# Tent: a Claude token refresh outside the tent ends every tented agent on that account

`tent-login-refresh-kills-start` · Task · bug, shuttle, claude

Depends on: [`hub-view-panel-fixes`](design-hub-view-panel-fixes.md)

## Seen

On the sandbox hub lyt (area-trial-lyt, 2026-12-14 20:47) the tented darn agent of dummy-r2-greet died mid-run.
Its pane ends with tenter's line: a process outside the start replaced, removed or renamed `~/.claude-account2/.credentials.json`, a read-only path or pin, so its mount no longer holds; the start is ended.
The agent policy pins the login read-only (`account-login`, `${account_dir}/.credentials.json`, `missing: refuse` in `internal/tenting/agentpolicy/grants.yaml`),
and the proxy route reads the access token from the same file.
Claude Code renews its OAuth login by replacing that file, and any unconfined session on the same account, such as an orch in a prime, does so on its own schedule.
So every tented agent on an account dies at the next renewal by any other session on it: a tented run cannot finish while another session shares its account.

## Idea

Keep the start alive across a renewal of the login by a process outside it.
Either the session gets no mount of the real file at all, since the proxy route already puts the token on each request from the file on the host,
or tenter learns a pin that follows a replacement of the file by an outside writer, which is ten:orch's to build.
The start still must not let the session replace the account's login or plant a token.