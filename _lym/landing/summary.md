# Keep the real Claude login outside tented sessions

A Claude session started inside tenter no longer holds the account's real login.
It runs on a confined config directory that holds a stand-in `.credentials.json`,
and tenter's `anthropic` route sets `Authorization` from the real login file at each request.
A token stolen from inside the session is the stand-in, which no provider accepts.

## What changes

- The shipped agent policy, `internal/tenting/agentpolicy/grants.yaml`, takes the shape of tenter's own fixture:
  - a `login_file` placeholder for the account's real login, which no grant reaches;
  - the `anthropic` route's `credential` reads `claudeAiOauth.accessToken` from `${login_file}` with scheme `Bearer`,
    and forwards no `Authorization` the session sends;
  - the route drops `authorization_tokens`, and the read-only `account-login` entry is gone.
- `tenting.ForAgent` takes a `tenting.Account` with a `ConfigDir` and a `LoginFile`, and fills `account_dir` and `login_file` from it.
  A policy that declares `account_dir` without `login_file` is refused, naming the shipped policy as the way forward,
  since such a policy would hand the provider the stand-in.
- `internal/shuttleengine/claudeengine/tentconfig.go` makes the confined directory before each start, one per account,
  under the new `claude-tent` directory in the per-user lym state directory (`lymdirs.ClaudeTentConfigDirName`).
  The directory is private to the user and links the entries every account shares from `~/.claude`.
  It copies the account's `.claude.json` once, so the session skips first-run setup,
  and writes the stand-in login over whatever the last start or session left there.
  The stand-in is the real login's OAuth object with both tokens replaced and an expiry a year ahead,
  written in one rename.
  A real login with no OAuth object refuses the start and names the login verb.
- Starts inside tenter set `CLAUDE_CONFIG_DIR` to the confined directory:
  the shuttle's launches, its opens and resumes, `NextTentAccount` and `LaunchedTentAccount`, and the operator's `lym claude run`.
- A confined run records the account's own directory as `login_dir` in `account.json`.
  Login renewal, the login-replaced check and `LoginFile` read the real login there.
  The held-token record of a confined run keeps the real token's digest and no expiry,
  so no renewal ahead of expiry restarts a session that tenter keeps supplied.
  The account guard names the credentials file only for a session that runs on the account's own directory.
- `lym claude login` always starts outside tenter, since the login it stores belongs in the account's own directory.
  `docs/overview.md` and `docs/tenter-network.md` say so, and the network page's policy block takes the new route.
- `go.mod` and `go.sum` move tenter to `v0.8.0`, which carries the route's login injection.

## Design decisions

- The confined directory sits beside the hub directories under the state directory and its name opens with no eight hex characters,
  so no grant on a hub's directory pattern covers it.
- The real login is never copied into the confined directory; only the stand-in is, rebuilt at every start.
  A session that rewrites the stand-in changes nothing the route reads.
- A login renewed in the account's own directory, by rename-replace or otherwise, counts at the next request,
  since tenter reads the file each time and a missing or bad field answers 502 without forwarding.

## To check by hand

- Start a tented session, such as `lym claude run` with tenting on, on an account with a real login.
  Confirm the session's `.credentials.json` holds the stand-in and the session still answers through the `anthropic` route.
  This needs the real network and a real login, which the tests do not use.
- Check that a renewal after a failed login in a confined run compares the real token's digest,
  as `recordLaunchLogin` in `internal/shuttleengine/claudeengine/loginrenew.go` records it.

## Parity with tenter's fixture

`TestAgentPolicy_MatchesTenterLymAgentTestData` in `internal/tenting/agentpolicy_test.go` is unchanged.
It reads `cli/testdata/lym-agent/grants.yaml` from the tenter module the build requires,
so the bump to `v0.8.0` makes it compare the shipped policy against the new fixture.

## Merge danger

**Door:** one-way
**Blast radius:** claudeengine

A hub that copied the new shipped policy into `_tenter/` holds a `login_file` placeholder that older code rejects,
so a revert of this change does not undo that copy.
The change reaches every Claude session start inside tenter, the login renewal, `lym claude login` and `lym claude run`.
