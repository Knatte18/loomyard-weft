## Goal

```markdown
## Decision

The operator chose, 2026-12-10: tenter stays a standalone binary, installed on its own, and lym starts it around each agent session it spawns.
Only agents run inside tenter; the orch, the dobby and the gates run as today.
When no `tenter` is on PATH, lym launches the agent without it.

## Why

Mounting tenter as `lym tenter` lets lym reach tenter's processes:
lym's root persistent flags (`-v`, `--envelope`, `--json`, `-h`) change how `lym tenter` behaves compared with `tenter`,
and lym's package initialisers, such as `internal/logger` opening `LYM_LOG_FILE`, run in tenter's role processes before the restriction.
A separate binary removes both.

## Change

- Remove the `lym tenter` mount and its section in `pattern/PATTERN-cli-cobra.md`.
- Lym looks for `tenter` on PATH and starts each agent session through it, with the agent's worktree as its area.
- With no `tenter` on PATH, lym starts the agent as today.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-10): Every LLM and every gate test run under tenter

Decision: Every LLM session lym starts runs under tenter, the orch and webster included, not only run agents. A gate's test run also runs under tenter, in a confinement with no network. lym's own programs that run no LLM and no code an agent wrote, such as the dobby and creel's daemon, run as today. With no tenter on PATH, everything starts as today.

Rationale: Code an agent wrote must never run unconfined: a test can read secrets and send them out if lym gate test runs it outside tenter. The orch is an LLM that reads agents' text, so an agent could steer an unconfined orch with bypass permissions.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
