# Hooks log every web search and fetch with its session and run

`area-web-hook-log` · Note · feature, shuttle, claude

## Seen (operator, 2026-12-05)

Everything an agent searches for and fetches on the web is to be logged: what was searched, which page, by which session and run.
Claude's WebSearch runs on Anthropic's side, so no proxy on this machine sees its queries.

## Idea

A tool hook logs each WebSearch query and each WebFetch URL with its session and run before the tool runs, at no cost in tokens,
and the log sits beside the event record.
A hook is a log, never a barrier: an agent can reach the web through the shell, which the proxy exit covers.
