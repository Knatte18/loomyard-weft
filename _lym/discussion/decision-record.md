## Goal

```markdown
## Problem

`internal/creelcli` runs far over its 60 s package budget in tier2: 152 s, and 104–110 s in the gate's re-run alone.
Almost all of it is the tented smoke rigs, each starting a real broker, tenter approval and daemon on a hub of its own:
`TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` (about 42 s), `TestSmokeTentedMergeTaskRunsItsStepsOnTheHost` (about 36 s)
and the git shim rig (about 28 s).

## Change

Restructure the package's tests the way loomcli, gatecli and reedcli were cut:
fewer, larger and broader tests under PATTERN-test-speed's test economy.

- Run the tented smoke flows as one broad flow over one hub, one tenter approval and one daemon,
  each check a step of that flow rather than a rig of its own.
- Fold the other test files' narrow tests into a few broad tests per family.
- Cut fixed waits, such as keep-warm cap waits, to the test seams the code already has, or give them one.
- Drop logged measurements that assert nothing.

## Acceptance

`internal/creelcli` runs within the default 60 s package budget in tier2 on its own,
with no `package_budget_exempt` entry, and keeps coverage of every path the smoke rigs reach today:
a tented caller reaching reed only through the broker, tented merge steps on the host, and tented git through the shim.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - short-keepwarm-cap-unmeasured-margin (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
