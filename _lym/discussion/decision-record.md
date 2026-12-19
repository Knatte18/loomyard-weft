## Goal

```markdown
## Problem

Each run keeps `loom drive`, an `--until-stop` keeper and its detached waiter, `loom checklist` and `creel hook-wait` alive.
`lym-idle-process-memory` bounded the go-git object cache and set GOGC for waiting commands,
but its review left two findings outside it:
no wait-only process is folded away, and no verb loads less;
and no heap profile or after figure was taken.
Its before table puts `loom step` at 167-227 MB and `beam dobby` at 264 MB.

## Scope

1. Fold each process that only waits for another into the process it waits on.
2. Load only what each verb needs at start.
3. Heap-profile every long-lived process kind, `gate` kinds included, from a test, and state the figures and a per-run total before and after in the change description.

Goal: a few MB per waiting process and tens of MB per run.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Start-floor heap scope and calls A to C

Decision: Calls A to C have leave: lym gate test --tier tier1 ./cmd/lym -- -run TestWaitingProcesses_StartHeapStaysWithinBudget -v, one at a time in the foreground, three at most, on the hub's gate host. The test measures each kind's start floor; the per-run total is process count per run times the start figures, with the earlier live before table quoted beside it. File the live after figures of grown processes (waiting loom step, dobby, pusher) as one board note.

Rationale: Grown heap needs live runs on an installed binary, which a run cannot take; the start floor and the process fold are what this change moves.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - checklist-and-hook-wait-not-folded-or-explained (class scope, severity MEDIUM, open in rounds 1)
  - in-process-loop-goroutine-panic-unmarked (class design, severity MEDIUM, open in rounds 1)
  - in-process-panic-recovery-untested (class design, severity MEDIUM, open in rounds 1)
  - package-level-regexp-load-left-outside-hubview (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
