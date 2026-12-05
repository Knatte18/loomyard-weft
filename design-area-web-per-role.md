# Only the roles that need it get web search and fetch

`area-web-per-role` · Note · feature, shuttle, claude

## Seen (operator, 2026-12-05)

Not every role needs the web; the operator asked whether only darn research runs should be allowed to search.

## Idea

lym launches each role with its own settings, so WebSearch and WebFetch can be left out for the roles that do not need them,
and the proxy exit enforces the same at the network.
Options for the operator:

1. Research runs, Discussion and the orch get the web, and every other role none (orch's recommendation).
2. Only darn research runs get the web.
3. Every role gets the web, and all of it is logged.

## Probed (area-access-probes, 2026-12-05)

Read in Claude Code's docs, not tested (`docs/research/platform/area-access-probes-2026-12.md`, question 4):
WebSearch runs on Anthropic's side, so a proxy on this machine cannot enforce which roles search.
The docs do not say where WebFetch makes its request, so whether the proxy would see it is open until a session behind the proxy is tried.
