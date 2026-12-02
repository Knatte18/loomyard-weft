## Goal

```markdown
## Seen (2026-12-02)

`farm-tmux-rest-diagnose` (report `docs/research/gate/farm-tmux-rest-2026-12-02.md`) ran whole packages on Septim's farm after `farm-run-shell-locale`:

- `internal/reedengine`: 1 failure, `TestStatus_ReportsOwnWindowStrandsFromTheSessionListing`.
  `SHELL=/bin/sh` is dash, which runs the last command of `-c` as a child,
  so a pane stays `sh` after `exec sleep` and `#{pane_current_command}` never shows `sleep`. It passes with `SHELL=/bin/bash`.
- `internal/loomcli`: 5 failures.
  Two driver tests need a registered Claude account the farm run lacks.
  One parses one JSON envelope but gets reed's `the pane runs with no memory cap` warning beside it, since a farm run has no user bus;
  `ReseededJacquard` follows on the same hub.
- `internal/farmserve`'s `TestRunnerMode`: 11 subtests fail when a runner starts inside a farm run, which already is one;
  the nested runner exits 1 after its commands ended.

## Idea

Tier2 is green on the farm:

- The farm runner sets `SHELL=/bin/bash`, and `TestRunnerMode`'s subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne` pins it.
- `TestRunnerMode` and any test that needs a registered Claude account run locally, never on the farm.
- Reed's no-memory-cap warning never reaches output a caller parses as JSON.
- The farm is switched off (`farm.enabled: false`, operator, 2026-12-02), so the run makes no farm call;
  the orch checks `./internal/reedengine` and `./internal/loomcli` on the farm once it is on again.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
