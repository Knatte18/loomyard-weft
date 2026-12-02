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

### Added after Discussion (parent, 2026-12-02): Account-reading tests seed their own registry

Decision: Neither (A) nor (B). TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps and TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver seed their own Claude account registry and login under the test's own HOME and XDG_STATE_HOME, so they pass on any machine, the farm included. TestRunnerMode needs nothing here: gate-tier-local-only keeps tier1 off the farm. If a test turns out to need a live Claude login, not just a registered number, report it and leave it unfixed rather than skipping it on the farm.

Rationale: A test that reads the machine's real account registry is not hermetic; (B) would leave it unrun whenever its tier lands on the farm, and (A) is a large gatecli change for two tests. The battencli tests that fail the same way on the farm are filed as a separate note.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
