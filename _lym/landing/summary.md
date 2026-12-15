# Keep the real Claude login outside confined sessions

A Claude session started inside tenter no longer holds its account's real login.
tenter v0.8.0 can set a trusted route's `Authorization` from a JSON field of a login file it reads at each request.
The shipped agent policy now uses that, and lym starts each confined session on a config dir of its own.
That dir holds a stand-in login with no real token.
A login renewed by any other session on the same account now counts at the confined session's next request, and the session is never ended over it.

## What changes

- **tenter v0.8.0.** `go.mod` pins `github.com/Knatte18/tenter v0.8.0` in place of the main-commit pseudo-version.
- **Agent policy** (`internal/tenting/agentpolicy/grants.yaml`) takes the shape of tenter's `cli/testdata/lym-agent/grants.yaml`:
  - it declares a `login_file` placeholder (`kind: file`) for the account's real login;
  - the `anthropic` route sets `Authorization` from `${login_file}`, field `claudeAiOauth.accessToken`, scheme `Bearer`;
  - the route no longer forwards the session's own `Authorization` and drops `authorization_tokens`;
  - the read-only `account-login` entry is gone.

  `docs/tenter-network.md` shows the same route and placeholder.
  The existing parity test holds the policy to tenter's fixture at the pinned version.
- **Placeholders** (`internal/tenting`). `ForAgent` takes a `tenting.Account` (config dir and real login file) and fills `account_dir` and `login_file`.
  It refuses a policy that declares `account_dir` without `login_file`.
  The refusal names the shipped policy and its approval as the way forward:
  such an older policy would send the stand-in token to the provider.
- **Confined config dirs** (`internal/shuttleengine/claudeengine/tentconfig.go`).
  Each account gets one under the per-user lym state dir, `claude-tent/<n>` (`claude-tent/default` for the default account).
  `lymdirs.ClaudeTentConfigDirName` names the dir.
  lym makes the dir ready before each confined start:
  - it links in the entries `~/.claude` shares with every account (`settings.json`, `plugins`, `CLAUDE.md`);
  - it copies the account's `.claude.json` when the dir has none, so Claude Code skips its first-run screens;
  - it writes a stand-in `.credentials.json`.

  The stand-in is the real login's `claudeAiOauth` object.
  Both tokens are replaced by `stand-in`, and its expiry is set a year ahead, so Claude Code never tries a refresh.
  A real login with no `claudeAiOauth` object refuses the start, naming `lym claude login <n>`.
- **The engine is told it is confined.** The runner sets the new `Spec.Confined` and `OpenSpec.Confined` before `Prepare`/`OpenLaunch`.
  It decides that the same way it decides to wrap the launch in tenter.
  A confined Claude launch exports the confined dir as `CLAUDE_CONFIG_DIR` on both its launch and resume lines.
  Its `account.json` records the confined dir and, in the new `login_dir`, the account's own dir.
  - Login renewal and `LoginFile` read `login_dir`.
  - The stand-in is not a guarded path, since the session may rewrite it with no effect.
  - The confined dir's links are still checked and repaired around the session.
    They name no register command, since the next confined start remakes a missing link.
- **Resume.** `TranscriptCarrier.CarryTranscript` and `SessionResumer.CheckResume` take a `confined` flag.
  A session restarted into tenter, for example after the tenting switch turns on, gets its transcript copied into the confined dir.
  It then resumes there.
  The known config dirs include every registered account's confined dir, so transcript and session-holder lookups find confined sessions.
- **TentAccountReader** answers the confined account, with `TentAccount.LoginFile` beside `Dir`.
  Its `CLAUDE_CONFIG_DIR` is always set to the confined dir.
  It also makes the dir ready, so code that lym runs for a confined session gets a resolvable `account_dir` too.
- **Operator sessions.** Inside tenter, `lym claude run` uses the same confined account (`OperatorLaunch.Tent`).
  `lym claude login` now always runs outside tenter.

## Design decisions

- **The confined dir lives under the per-user lym state dir, one per account, shared across hubs.**
  It is machine state lym owns, named by `lymdirs`.
  The policy's `lym-state-*` grants name specific entries, and `claude-tent` matches none of them, the hub-dir pattern included.
  So only the `account_dir` grant reaches it.
  The real login stays at `~/.claude-account<n>/.credentials.json` (or `~/.claude/.credentials.json`), which no grant reaches.
  tenter refuses a start where one does.
- **`lym claude login` runs outside tenter.** Inside tenter it would run on the confined dir, which already holds a stand-in, so the login could not land in the account's own dir.
  This replaces the earlier rule that both `run` and `login` start inside tenter while tenting is on.
- **An older hub policy is refused rather than run.** A hub whose `_tenter/grants.yaml` predates this change declares `account_dir` and not `login_file`.
  Its route would check the session's `Authorization` against the stand-in and forward it, and the provider would answer 401.
  The start is therefore refused with the copy-and-approve way forward.
  The operator has to copy the shipped policy into each hub's `_tenter/` and approve it before tented sessions start again.
- **The stand-in is the held login.** A confined launch records the stand-in's token as the one its session holds.
  Its expiry is a year ahead, so the restart ahead of login expiry never acts on a confined session.
  The real login is kept fresh by the existing machine-wide renewal outside every tent.
  A failed login still renews the real login from outside and resumes the session.
- **Left as is.** The death cause for a session tenter ended over a replaced login file can no longer fire under the shipped policy.
  It is left in place for a separate removal.
  A stored pane line replayed after a reboot keeps the config dir its launch chose.
  A tenting switch flipped while the machine was down therefore needs the session restarted afresh.

## Tests

- `tenting`: `TestForAgent` rows fill both account placeholders.
  Other rows refuse an account with no login file, and a policy with `account_dir` alone.
  The hub-shaped start test runs on a confined dir with the real login outside it.
- `claudeengine`: `TestTentAccountReader` checks for each case:
  - the confined dir, login file and `CLAUDE_CONFIG_DIR`;
  - the stand-in's exact content and expiry;
  - the seeded `.claude.json` and the shared settings link;
  - the refusal of a login with no OAuth object.

  `TestPrepare_AConfinedLaunchRunsOnTheConfinedConfigDirectory` checks the exported dir, the `account.json` record, the guarded paths and the links.
  `TestClaude_ResumeFollowsTheRunDirRecord` gains a confined resume.
- `shuttleengine`: `TestTentAccount` expects `--set` for both placeholders, and each tented session start checks the engine was told `Confined`.
- `tenternetdoc` checks the doc's `login_file` placeholder.
  The creel broker smoke test fits the policy to the confined dir.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
