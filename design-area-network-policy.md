# Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels

`area-network-policy` · Note · enhancement, shuttle, claude

Depends on: [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md)

## What was decided (operator, 2026-12-08)

Agents must never be able to send the local source code anywhere in bulk.
Research agents keep access to the source, since research is often about what fits the code.
tenter's project `netconfine` builds the mechanism:
a network namespace with loopback only, whose only way out is a Unix socket to a proxy tenter runs outside;
trusted hosts unlimited, every other public host allowed but logged with upload budgets, localhost, LAN and metadata denied.

## Where the policy lives (2026-12-10)

lym runs tenter as `lym tenter`, its CLI unchanged, and wraps itself once in `lym tenter run`.
The mount of tenter's CLI as `lym tenter` is built (367c52a6c, tenter v0.2.0); the wrap-once is not, and the area still confines through tenter's `Restrict`.
The policy is tenter's own config in the hub's `_tenter/` directory in Bolt, which the operator edits by hand
and lym's agents may read but never edit.
lym fills only `TENTER_CONFIG_DIR` and the config's placeholders, such as the agent's account.
So lym writes no grant list and no `env` or `network` section; the area's own grants file and `lym config area` go with the move to tenter.

## Idea

- Ship a starting `_tenter/` network section in lym's docs for the operator to copy:
  the environment keep list, trusted hosts Anthropic's API and GitHub for the hub's own repositories,
  and package registries as budgeted public hosts.
- Code sessions run Claude Code with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, so the policy needs no telemetry hosts.
- Credentials for trusted hosts stay outside the confined process, as tenter's proxy injects them:
  git origins move from ssh to HTTPS through the proxy, Claude reaches the API through `ANTHROPIC_BASE_URL`.
- Operator decision (2026-12-09): every Claude run in LoomYard uses one of the operator's several subscription logins,
  never an API key.
  The api.anthropic.com route forwards the program's own Authorization, pinned by tenter's `tenter-route-auth-pin`:
  a placeholder lym fills per start names the credentials file of the agent's own account and the JSON field holding its token,
  and the route refuses any other token.
  That file lies outside every write grant; settle how Claude Code's token refresh writes it from outside the confinement.
- GitHub's route strips the program's credentials, injects the hub's token from a file outside the confinement,
  and allows pushes only to the hub's own repositories by path.
- lym's supervisor, outside the confinement, watches tenter's events file and sends a budget alert to the hub's orch over creel and to Slack.
- lym closes the channels outside the network: what the Slack relay forwards, creel to a less confined hub,
  `lym selfreport`, and host-side git that would run hooks or repo-local config an agent wrote.

## Waits on

tenter's tag of `netconfine`, which ten:orch posts to ly:orch.
