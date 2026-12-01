## Goal

```markdown
Two findings in `internal/gatecli`'s tests, bundled by the operator (2026-12-01) because both make gate runs slow or flaky and touch the same package.

## The test binary exceeds the gate memory cap

### Seen (2026-12-01)

The memory guard killed `internal/gatecli`'s test binary in hub gate runs of seven worktrees, at 13s or so into tier1 or tier2, with no test failed:
farm-tier-run 9626 MB and 5009 MB, fabric-core-records-guards 4980, farm-chooser 4889, farm-runner-namespaces 4488, dobby-tick-judges-all-runs 4285, claude-numbered-accounts 4195; the cap was `gate.memory_quit_mb` 4096.
Run alone, `lym gate test --tier 2 ./internal/gatecli` passes in about 50s.
The orch raised `gate.memory_quit_mb` to 6144 in the hub's `gate.yaml` the same day to unblock landings.

### What to do

Find what in `internal/gatecli`'s tests holds that much memory (farm rigs, built binaries, parallel subtests), and cut it or split the package so its tiers stay under 4096 MB.
Then lower `gate.memory_quit_mb` in the hub's `gate.yaml` back to 4096.

## Farm integration tests fall back to local under load

### Seen (2026-12-01)

In `dobby-tick-judges-all-runs`, `TestFarmRunPassIsCarried` once ran its inner gate call on this machine instead of the test's own farm, while two other worktrees ran tier2.
It passed on its re-runs.
The test writes no config after `rig.startFarm`, so the config-rewrite race that `7a38ba6ea` worked round for `TestFarmRunMatchesLocal` (note `config-write-non-atomic`) does not explain it.

Since `d75ca2c81` (`farm-chooser`), a call also queues locally when this machine is expected to finish first.
The farm wins only a tie or an earlier finish, so a farm holder that has not yet left the queue can send a call here with no fault.
That landing made two farm tests wait for an empty farm or write run records for this reason.

`81ad917b3` (`dobby-tick-judges-all-runs`) made `callEnv` clear every `LYM_` variable the test process inherited, for every call these tests start.
It also made the `tier6` case of `TestFarmRunMatchesLocal` wait for the farm to connect before its first gate call and print that gate call's output when its host check fails.
It did not change `TestFarmRunPassIsCarried`, and whether the cleared variables caused this sighting is not established.

### What to do

Find why the route falls back under load (`internal/gatecli/farmroute.go`): a dial or grant timeout too short for a loaded machine is the likely suspect.
Check the machine choice (`internal/gatecli/farmchoice.go`) for tests that assert a farm host and do not wait for an empty farm.
Make the other farm integration tests that assert a farm host print the inner gate's output and the fallback reason when they get none.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-01): No test seam: memory peak and farm fallback have no failing test on the merge base

Decision: Red-first does not apply. The memory peak is bounded per test binary (heavytree units, gate test 1, farm test 2) and lymbin streams binary copies; no test fails before the fix. The farm fallback flake has no reachable seam: the farm tests now print the inner gate output naming the fallback cause, and TestFarmRunMatchesLocal waits for an empty farm before each farm call.

Rationale: The run found no test that fails on the merge base for either defect; the memory guard reports a peak only when it kills, and the fallback did not reproduce statically.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - hub-cap-not-lowered-to-4096 (class decision, severity MEDIUM, open in rounds 1)
  - memory-goal-unmeasured-under-bound (class decision, severity MEDIUM, open in rounds 1)
  - no-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
  - timed-window-covers-heavy-tree-wait (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
