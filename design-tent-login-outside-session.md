# Keep the real Claude login outside tented sessions

`tent-login-outside-session` · Task · enhancement, fabric · starting · Worktree-Create

Depends on: [`tent-drop-bolt-git-grants`](design-tent-drop-bolt-git-grants.md)

## Seen

Tenter's main (dfd1564) can inject the Claude login into a trusted route.
A route's credential names a JSON field, as a dotted path, and a scheme, such as Bearer.
Tenter reads the field from `credential.file` at each request, so a login renewed by rename-replace counts at the next request.
A missing or bad field answers 502 and forwards nothing.
Tenter's `cli/testdata/lym-agent/grants.yaml` fixture now has this shape:

- a `login_file` placeholder for the real login;
- its anthropic route sets `Authorization` from that file with field `claudeAiOauth.accessToken`;
- the route drops `authorization_tokens` and no longer forwards the session's own `Authorization`;
- the read-only account-login entry is gone.

Lym's tented agent sessions still hold the real login inside their config dir.

## Idea

Move lym's tented starts to that shape, so a confined session never holds a real token:

1. Move lym's agent policy to tenter's fixture shape, `login_file` included.
2. Before each confined start, write a stand-in `${account_dir}/.credentials.json`.
   It holds no real token and an expiry far ahead.
3. Run confined sessions on a `CLAUDE_CONFIG_DIR` apart from the unconfined sessions' login,
   since the real login must lie outside the session's config dir.
4. Update the parity test between lym's agent policy and tenter's fixture.

This needs the tenter release that carries dfd1564; bump `go.mod` and `go.sum` to it.
