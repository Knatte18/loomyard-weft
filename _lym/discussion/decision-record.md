## Goal

```markdown
## Problem

On the farm, the memory guard killed `lym.test` of `cmd/lym` three times at 4168-4209 MB,
over `gate.memory_quit_mb`'s 4096 MB.
The logs are under `_bolt/.lym/gate/runs/`:

- `20261214T074050Z-tier1-4126245.log`
- `20261214T074914Z-tier1-100817.log`
- `20261214T113545Z-tier1-2645478.log`

The binary held 3032-3055 MB itself and its child processes 1135-1154 MB, mostly a Go link at 646-659 MB;
the dotnet compile held under 300 MB.
Task `farm-tier1-cmd-lym-oom` kept its compile settings (`-maxcpucount:1`, `DOTNET_gcServer=0`) and left this cause open.

## Design

Bring the `cmd/lym` tier1 run under the farm memory limit from the test side:

- Find which `cmd/lym` tests hold the binary's ~3 GB.
- Find which tests run the Go linker, and bound them.
  The candidates were found by grep only and are unverified:
  `crosscompile_test.go`, `main_integration_test.go`, `tierpurity_test.go`, `spawnobservability_test.go`
  and `treesitterlink_integration_test.go`.

The run changes no gate config.
When the test-side bound does not get the run under the limit, report the measured figures;
a higher `gate.memory_quit_mb` is then the operator's or orch's decision.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-whole-run-memory-unmeasured (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
