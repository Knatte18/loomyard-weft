# Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels

`area-network-policy` · Task · sketch, shuttle, claude

Decision record: [Sketch](decision-area-network-policy.md)

Depends on: [`tenter-placeholders-state-probe`](design-tenter-placeholders-state-probe.md), [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md), [`creel-cross-hub-reply-sender`](design-creel-cross-hub-reply-sender.md), [`shuttle-run-record-stale-save`](design-shuttle-run-record-stale-save.md), [`reed-down-kills-shared-server`](design-reed-down-kills-shared-server.md), [`dobby-tidy-notice-stalls-tick`](design-dobby-tidy-notice-stalls-tick.md)

## What was decided (operator, 2026-12-08)

Agents must never be able to send the local source code anywhere in bulk.
Research agents keep access to the source, since research is often about what fits the code.
tenter's project `netconfine` builds the mechanism:
a network namespace with loopback only, whose only way out is a Unix socket to a proxy tenter runs outside;
trusted hosts unlimited, every other public host allowed but logged with upload budgets, localhost, LAN and metadata denied.

## Where the policy lives (operator, 2026-12-10)

While the layered switch `shuttle.tenting` is on, lym starts each LLM session it spawns, the orch's included, through the standalone `tenter` binary,
and runs the worktree code its own programs start inside it too, such as gate tier commands, card Verify lines, Drift and rename checks (c8d19684a, 54b780b01).
lym's programs that run no LLM and no agent-written code, such as the dobby and creel's daemon, run outside it.
The policy is tenter's own config in the hub's `_tenter/` directory in Bolt, which the operator edits by hand
and lym's agents may read but never edit.
lym fills only `TENTER_CONFIG_DIR` and the config's placeholders at each agent start.
So lym writes no grant list and no `env` or `network` section.

Built (523033968): every agent start sets `TENTER_CONFIG_DIR=<bolt>/_tenter`,
and passes the placeholders `worktree`, `bolt`, `git_common_dir` and `bolt_git_common_dir` as `tenter run --set`,
each only when the policy's `grants.yaml` declares it under `placeholders`.
The account placeholder below is not built yet.

## Idea

- Ship a starting `_tenter/` network section in lym's docs for the operator to copy:
  the environment keep list, trusted hosts Anthropic's API and GitHub for the hub's own repositories,
  and package registries as budgeted public hosts.
  Gates read the same `_tenter/` policy as agents (54b780b01), so the section also covers what gate tiers reach.
- Code sessions run Claude Code with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, so the policy needs no telemetry hosts.
- Credentials for trusted hosts stay outside the confined agent, as tenter's proxy injects them:
  git origins move from ssh to HTTPS through the proxy, Claude reaches the API through `ANTHROPIC_BASE_URL`.
- Operator decision (2026-12-09): every Claude run in LoomYard uses one of the operator's several subscription logins,
  never an API key.
  The api.anthropic.com route forwards the program's own Authorization, pinned by tenter's `tenter-route-auth-pin`:
  a placeholder lym fills per agent start names the credentials file of the agent's own account and the JSON field holding its token,
  and the route refuses any other token.
  That file lies outside every write grant; settle how Claude Code's token refresh writes it from outside the confinement.
  Built (e6a21ef9b): a session launch is refused when its tent can write the account's `.credentials.json`,
  so a session under tenter cannot refresh its token in that file itself.
- GitHub's route strips the program's credentials, injects the hub's token from a file outside the confinement,
  and allows pushes only to the hub's own repositories by path.
- The dobby, outside tenter, watches tenter's events file and sends a budget alert to the hub's orch over creel and to Slack.
- lym closes the channels outside the network that an agent reaches:
  what the Slack relay forwards, creel to a less confined hub, and `lym selfreport`.
  Built (7a399a741): lym's host-side git runs no repository hook and no program the repository config names.

## Waits on

tenter's tag of `netconfine`, which ten:orch posts to ly:orch.
