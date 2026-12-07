## Goal

```markdown
## What was seen (2026-12-07)

Pairing the Python hub `pyt` with the septim farm, `lym gate farm pair` succeeded while the hub's prime had no `.venv`.
Without it the listener reads no Python toolchain, so every tier run would have stayed on the local host with no word why.
pyt:orch found it only by reading `python-hub.md` and built the venv with `gate.build`'s own command.

## Idea

`lym gate farm pair`, and a gate call that keeps a tier local for the same reason,
names the missing toolchain source for a farm language and the command that makes it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - python-way-forward-may-remake-same-system-venv (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
