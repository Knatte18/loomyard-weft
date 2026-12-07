# Probe a Codex session web call before a Codex web hook

`codex-web-hook-probe` · Task · research, codex, claude

Depends on: [`autonomy-answerer`](design-autonomy-answerer.md), [`area-claude-login-print`](design-area-claude-login-print.md)

## Seen

`area-web-hook-log` logs web lookups through a Claude hook on WebSearch and WebFetch only.
Its review (F1, PATTERN-engine-parity) found Codex sessions get no web hook; the fixer found no source showing a Codex web tool that Codex hooks can see.
The change description states the gap as unconfirmed.

## Idea

Probe a real Codex session: make one web call and capture what its hooks receive.
If a hook sees it, build a Codex web hook and a WebLookupParser for Codex; if not, record that Codex web calls stay unlogged.