# Hooks log every web search and fetch with its session and run

`area-web-hook-log` · Task · feature, shuttle, claude · draft

Depends on: [`area-session-folders`](design-area-session-folders.md)

## Seen (operator, 2026-12-05)

Everything an agent searches for and fetches on the web is to be logged: what was searched, which page, by which session and run.
Claude's WebSearch runs on Anthropic's side, which is fine: the network stays open and no proxy is built (operator, 2026-12-05).

## Idea

A tool hook logs each WebSearch query and each WebFetch URL with its session and run before the tool runs, at no cost in tokens,
and the log sits beside the event record.
A hook is a log, never a barrier.

## Probed (area-access-probes, 2026-12-05)

Read in Claude Code's docs, not tested (`docs/research/platform/area-access-probes-2026-12.md`, question 4):
a PreToolUse hook receives WebSearch's `query` and WebFetch's `url`.
The field tables were read through a summary of the hooks page, not verbatim, so the run confirms the fields first.
