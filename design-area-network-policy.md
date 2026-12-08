# lym side of tenter network confinement: policy, alerts and the channels tenter cannot see

`area-network-policy` · Note · enhancement, shuttle, claude

Depends on: [`lym-calls-tenter`](design-lym-calls-tenter.md)

## What was seen (2026-12-08)

Operator requirement, relayed by ten:orch: agents must never be able to send the local source code anywhere in bulk.
The operator rejected research agents without source access, since research is often about what fits the code.
tenter plans the mechanism (the caller's list decides):
per start, a network section and an env section in the grants file;
a netns with loopback only; the only way out a Unix socket to a proxy tenter runs outside;
trusted hosts unlimited, every other public host allowed but logged with upload budgets, localhost, LAN and metadata denied.

lym is the caller, so lym writes that policy and closes the channels tenter cannot see.

## Idea

- lym writes the network and env sections of every start's grant list:
  trusted hosts Anthropic's API and GitHub for the hub's own repositories, package registries as budgeted public hosts.
- Code sessions run Claude Code with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, so the policy needs no telemetry hosts.
- Credentials for trusted hosts stay outside the confined process, if tenter's proxy injects them:
  git origins move from ssh to HTTPS through the proxy, Claude reaches the API through `ANTHROPIC_BASE_URL`.
- lym's supervisor, outside the area, watches tenter's events file and sends a budget alert to the hub's orch over creel and to Slack.
- lym closes the channels outside the network: what the Slack relay forwards, creel to a less confined hub,
  `lym selfreport`, and host-side git that would run hooks or repo-local config an agent wrote.

Also waits for tenter's network policy.
lym's own Landlock and seccomp code is already gone (662f724f2), and every area start refuses until lym calls tenter.
