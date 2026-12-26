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
- Session beat: a Codex session never touches `shuttleengine.SessionBeatFileName`,
  so a Codex llm driver inside one tool call longer than `shedverbs.DriverBeatStale` can read as not driving.
- Asking state: Codex records no end of an ask, since it does not implement `shuttleengine.AskEndRecorder`,
  so a session reads as asking from a permission dialog until its turn ends, also while the agent works on.
- Cost: Codex implements no `MessagePricer`, so its dollar cost stays unknown.
- No fork audit and no transcript reading.

## Web lookups

`area-web-hook-log` logs web lookups through a Claude hook on WebSearch and WebFetch only.
Its review found Codex sessions get no web hook, and no source showed a Codex web tool that Codex hooks can see.
Probe a real Codex session: make one web call and capture what its hooks receive.
If a hook sees it, build a Codex web hook and a `WebLookupParser` for Codex; if not, record that Codex web calls stay unlogged.

## Idea

Take each gap above in turn: close it where Codex offers a way, and where it does not, record the seat as Claude-only with the reason.

## Codex as the darn writer

Whether Codex may write a darn run is decided here too.
One small task gave the same fix as the landed one, in about 13 minutes against 6
(`docs/research/codex/darn-writer/codex-darn-writer-bench-neve-2026-11-17/report.md`).
That is too little to decide on, and its cost is unknown while lym has no Codex prices.
