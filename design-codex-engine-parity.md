# Run any seat on Codex in place of Claude

`codex-engine-parity` · Note · enhancement, codex, shuttle

## Aim

Any seat in LoomYard should run on Codex in place of Claude, with everything else the same.
`internal/shuttleengine/codexengine` already drives the Codex TUI in a reed pane, with hooks, shell guards, creel delivery and skills,
but several seats and features refuse or fall short on it.

## Gaps seen in the code

- Read-only seats: Codex cannot deny a path before `apply_patch` runs, so a start refuses a read-only run on it.
- Advisor: a spec naming an advisor refuses the launch, since Codex has no advisor tool.
- Fork seats: a fork seat cannot start on Codex (`internal/shuttlecli/manifest.go`).
- Shell guards fail open: a hook that fails to run lets the call through, so a guard is a guardrail and not a barrier.
- Subagents: Codex runs no subagent whose calls reach the hooks.
- Resume: Codex mints its session id at the first turn, so the resume line starts nothing.
- Liveness reads unproven, since Codex has no session registry.
- Cost: Codex implements no `MessagePricer`, so its dollar cost stays unknown.
- No fork audit and no transcript reading.

## Web lookups

`area-web-hook-log` logs web lookups through a Claude hook on WebSearch and WebFetch only.
Its review found Codex sessions get no web hook, and no source showed a Codex web tool that Codex hooks can see.
Probe a real Codex session: make one web call and capture what its hooks receive.
If a hook sees it, build a Codex web hook and a `WebLookupParser` for Codex; if not, record that Codex web calls stay unlogged.

## Under tenter

A tented Codex session reaches no model API under the starting network section in `docs/tenter-network.md`:
it holds only the `anthropic`, `github` and `github-api` trusted routes.
A Codex session under tenter needs:

- a `chatgpt` trusted route to the Codex backend, with the headers and allow patterns the Codex CLI sends;
- a base URL lym passes on the Codex command line, pointing at that route on the proxy port;
- a pinned token file under a placeholder lym fills at each start, as `account_dir` is for Claude.

## Idea

Take each gap above in turn: close it where Codex offers a way, and where it does not, record the seat as Claude-only with the reason.
