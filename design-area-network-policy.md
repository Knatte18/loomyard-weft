# lym side of tenter network confinement: policy, alerts and the channels tenter cannot see

`area-network-policy` · Note · enhancement, shuttle, claude

## What was decided (operator, 2026-12-08)

Agents must never be able to send the local source code anywhere in bulk.
Research agents keep access to the source, since research is often about what fits the code.
tenter's project `netconfine` builds the mechanism, and the caller's list decides:
per start, an `env` section and a `network` section in the grants file;
a network namespace with loopback only, whose only way out is a Unix socket to a proxy tenter runs outside;
trusted hosts unlimited, every other public host allowed but logged with upload budgets, localhost, LAN and metadata denied.
lym is the caller, so lym writes that policy and closes the channels tenter cannot see.

## Since (board tidy, 2026-12-08)

29eac013c (`lym-calls-tenter`) landed: lym pins tenter v0.1.0, filesystem only, and writes no network or environment policy.
The area's grant list now lives in `area-<hub key>.grants.yaml` beside the area file in the user's lym config directory,
written only by `lym config area` from a host shell; the hub key `area.grants` is retired.
This note moves lym to the tenter version that carries `netconfine`, in a change of its own.

## Idea

- Move lym's tenter dependency to the tag that carries `netconfine`, and write the `env` and `network` sections of every start's grant list,
  in the grant list file above:
  the environment keep list, trusted hosts Anthropic's API and GitHub for the hub's own repositories,
  and package registries as budgeted public hosts.
- Code sessions run Claude Code with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, so the policy needs no telemetry hosts.
- Credentials for trusted hosts stay outside the confined process, if tenter's proxy injects them:
  git origins move from ssh to HTTPS through the proxy, Claude reaches the API through `ANTHROPIC_BASE_URL`.
- lym's supervisor, outside the area, watches tenter's events file and sends a budget alert to the hub's orch over creel and to Slack.
- lym closes the channels outside the network: what the Slack relay forwards, creel to a less confined hub,
  `lym selfreport`, and host-side git that would run hooks or repo-local config an agent wrote.
- Operator decision (2026-12-09): every Claude run in LoomYard uses one of the operator's several subscription logins,
  never an API key.
  The area keeps it so,
  so the api.anthropic.com route forwards the program's own Authorization, pinned by tenter's `tenter-route-auth-pin`:
  lym names, per start, the credentials file of the agent's own account and the JSON field holding its token,
  and the route refuses any other token.
  That file lies outside every write grant; settle how Claude Code's token refresh writes it from outside the area.
- GitHub's route strips the program's credentials, injects the hub's token from a file outside the area,
  and allows pushes only to the hub's own repositories by path.
- When the tag also exports an access name for making a socket and removing a file (asked of ten:orch, creel #6884),
  narrow the rule on the hub's creel directory (`internal/areaengine/ruleset.go`) from tenter's write access to that name,
  and turn the area test's file write there back into an expected denial.

## Waits on

tenter's tag of `netconfine`: ten:orch posts it to ly:orch.
