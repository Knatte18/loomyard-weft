# Agents reach the web only through one logged lym gateway with a module per kind of access

`area-net-gateway` · Note · feature, creel, cwd

Depends on: [`closed-area`](design-closed-area.md)

## Seen (operator, 2026-12-05)

Blocking an area's network by site is too strict: much of what research needs sits where nobody knows in advance.
The closed area's design leaves TCP and UDP open (D16), so nothing records what an agent reached.

## Idea

An agent in an area has no network of its own.
It reaches the outside only through one lym module, a gateway outside the area,
which has a module per kind of access: web search, fetching a page, reading a GitHub repository and the like.
The prowler plugin's skills are a model for those modules.
The gateway logs every request: what was searched, which page was fetched, by which session and run.
It blocks no site by default.
An operator strict about network access can narrow it in config to a list of sites, such as GitHub, Wikipedia and the Linux docs;
the gateway then refuses and logs every other request, and the area contract names that list.

Questions the design answers:

- The traffic that cannot go through a module: Claude's own API, git against origin, and package downloads for Go, NuGet and pip,
  each as a fixed exit or a module of its own.
- Claude Code's own WebSearch and WebFetch tools: which of them run on the agent's machine and so must go through the gateway.
- How the area keeps every other connection out, since Landlock cannot filter by address: a network namespace, for one.
- How the gateway's log is read and kept, beside the event record.
