## Goal

```markdown
Loomyard drops all tenting; a new tenter is designed in a repository of its own that knows nothing of Loomyard (operator, 2026-12-22).
This task removes the tent around LLM sessions.

## Remove

- The wrap around each session in `internal/shuttleengine`, its engines and `internal/shuttleengines`.
- The account and login placeholders a tented session gets, in `internal/claudecli` and the Claude engine.
- The tent's use in `internal/beamcli` and `internal/websterengine`.
- `shuttle.tenting` and every value of it.

## Rules

- Delete; build nothing in its place. A session starts, resumes and logs in as it does today with `shuttle.tenting` `false`.
- Retire `shuttle.tenting` the way lym retires other keys: a hub or worktree whose config still sets it, to any value, loads and starts sessions.
- Delete from `internal/tenting` only what this cut leaves unused. The rest goes later.
- Keep what protects without a tent, as `docs/research/llm-code-run-unconfined.md` lists it.
- Delete the tests, docs, PATTERN entries, contracts and stencil passages that describe the removed part. Add no test that something is gone, beyond the retired key's load.
- Research records under `docs/research` and `docs/benchmarks` stay as they are.
- The removed code stays readable at the tag `before-tenting-removal`.

## Done when

The tree builds, its gates pass, and no session of lym can start in a tent.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-f1b5ed -->
- Ruled by arbiter on 2026-12-22, on finding F1, at round 1 at Code-Bouncer of run tent-out-4-sessions: Accept the gap and build no repair: a tented Claude strand of an older build, revived from its stored pane line, keeps the old \`claude-tent\` config directory, whose stand-in login the provider refuses, as it did with \`shuttle.tenting\` false, so such a strand is started anew; the change description names this limit where it says older state still works.
<!-- /lym:ruling arbiter-r1-f1b5ed -->
