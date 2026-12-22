# Remove the tent around LLM sessions and retire shuttle.tenting

`tent-out-4-sessions` · Task · enhancement, shuttle, cli, docs · draft

Depends on: [`tent-out-1-exits`](design-tent-out-1-exits.md), [`tent-out-3-code-runs`](design-tent-out-3-code-runs.md)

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