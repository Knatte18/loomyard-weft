# Research strand with open web and no source; code sessions get no open web

`research-strand-no-source` · Note · enhancement, shuttle, claude

Depends on: [`area-to-tenter`](design-area-to-tenter.md)

## What was seen (2026-12-08)

Operator requirement, relayed by ten:orch: agents must never be able to send the local source code anywhere.
tenter plans network confinement: a process gets no network of its own and leaves only through a proxy tenter runs outside,
with a policy per start.
Open web and source access cannot share a process, so there are two roles:
an agent that reads source gets a strict allowlist (Anthropic's API, GitHub with a token scoped to our repositories,
the package registries),
and a research agent gets the open web but no read grant on source.

Today lym has no such split.
Every run, profile `research` included, runs a Claude session in a task worktree with source,
and Claude Code's WebFetch fetches from the session's own process, as do its subagents.
So a code session reaches any URL.

## Idea

- lym starts a research strand under its own tenter start: no read grant on any hub's source, the open-web policy.
- A code session hands a web question to that strand over creel and gets the answer back as untrusted text.
- Code sessions deny WebFetch, so an agent gets a clear refusal and the way to the research strand instead of a network error.
- Code sessions run Claude Code with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, so the allowlist needs no telemetry hosts.
- git origins move from ssh to HTTPS with the scoped token, since the proxy carries HTTPS.

Waits for lym to call tenter (E3 `area-to-tenter`) and for tenter's network policy.
