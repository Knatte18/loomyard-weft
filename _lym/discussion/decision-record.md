## Goal

```markdown
Darn bundle of reed work (operator, 2026-12-03: mix everything together for fewer runs).
Add the button first, then cut the tests of both packages.

# Part: reed-autonomy-button

### Idea (operator, 2026-12-03)

Reed's status line gets an autonomy button beside its `slack` and `away` buttons.
It shows the hub's `beam.autonomy` level and steps it on click, off, on and full,
so the operator can turn on full autonomy in the evening with one click and walk away.
A click writes the setting through `lym config beam`, as a hand edit would, so the change is committed and the orch sees it.

# Part: broad-tests-reedengine

### Seen (2026-12-03)

`internal/fabricengine` replaced its 466 narrow tests with 24 broad flow tests (`42172d7c2`),
with its rules moved to table rows in `internal/fabriccore` at tier 0.
Its `tier1` package time fell from 155.3 s to a median of about 6 s on neve,
measured in `docs/research/speed/fabric-engine-redesign-2026-12.md`.
The package in this task's title is exempt from the gate's time budget in the hub's `gate.yaml` `package_budget_exempt`.

### Wanted

The package in this task's title gets the same cut, shaped like `broad-tests-gatecli` and `broad-tests-loomcli`,
following scribe:testing's Coverage rules, `PATTERN-test-speed`'s Test economy and `PATTERN-fabric-core`'s rule split:

- narrow tests over real processes or repositories become a few broad flow tests through the exported API;
- a rule that needs its corners tested moves into a pure part tested by table rows at tier 0;
- the package's `tier1` time is measured with `--host local`, three runs before and three after, with at most one rerun;
- the package's `package_budget_exempt` row is lowered or removed, reported to the orch, which edits it from the prime.

The same cut applies to `internal/reedcli`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Reed timing runs at tier 2

Decision: Time internal/reedengine and internal/reedcli with --host local --tier 2 --no-carry -count=1: 3 runs per package before the cut on 8808bc6de and 3 after, at most one rerun per package and side for a cause outside the package, plus one check run after. Tier 1 is not measured.

Rationale: Nearly all of these packages' tests are tier-2 tmux tests (reedengine 91 of 92), so a tier-1 time would measure almost nothing; the budget rows the cut lowers cover the tier-2 time.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - before-side-commit-departs-from-decision (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
