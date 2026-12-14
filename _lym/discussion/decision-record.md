## Goal

```markdown
## Problem

A gate farm runs a separate program, `lymfarm` (`cmd/lymfarm`), which the hub's machine installs and starts in the farm machine's WSL2 distribution
as the farm user (`docs/gate-farm.md`).
The operator wants one binary: `lym` does everything, and a machine that is only a farm, such as Septim, runs `lym` too (operator, 2026-12-14).

## Design

- `lym` takes `lymfarm`'s role as a verb of its own, `lym farm serve`, with the same behaviour, flags and limits as `lymfarm` today.
- `lym gate farm pair`, the farm's install and update over SSH and the setup script install and start `lym` in the distribution,
  still as the unprivileged farm user, never root.
- A farm machine that still holds `lymfarm` from an earlier pairing moves to `lym` at its next update, with no step of the operator's beyond the ones a pairing asks for today.
- `cmd/lymfarm` and every build, install and doc step for it go away; `docs/gate-farm.md` describes the farm as `lym` serving.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - bare-farm-forms-untested (class scope, severity MEDIUM, open in rounds 1)
  - dev-farm-server-not-static (class decision, severity MEDIUM, open in rounds 1)
  - restored-lymfarm-restarted-with-farm-word (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-43b7a5 -->
- Ruled by arbiter on 2026-12-14, on finding F2, at round 1 at Code-Bouncer of run lym-farm-serve: Accept the gap: a dev hub's lym reaches the farm as built, dynamically linked, and a farm whose C library cannot run it refuses that build through its update probe and keeps its own; the production lym stays static and the dev build is unchanged.
<!-- /lym:ruling arbiter-r1-43b7a5 -->

<!-- lym:ruling parent-d18058 -->
- Ruled by parent on 2026-12-14, on finding F2: Build the dev lym statically too outside macOS, so a dev hub's farm runs the same static server lymfarm was
<!-- /lym:ruling parent-d18058 -->
