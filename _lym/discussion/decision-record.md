## Goal

````markdown
Imported from [issue #449](https://github.com/Knatte18/loomyard/issues/449).

## What happened

A plan card asked a tmux-tier test to set `claude.keep_warm_cap` to a few seconds, and the claude config refuses a cap under 60 seconds.
The test therefore waits out several 60-second caps.
The friction note:

> The card asks for `claude.keep_warm_cap` of a few seconds, but the claude config refuses a cap under 60 seconds.
> The test therefore waits out five 60-second caps and takes about 310 seconds, far over tier2's 60-second package budget.
> A `gate.package_budget_exempt` entry for `internal/creelcli` is a guard key only the parent can set.

`Weave` then halted `blocked` (`escalation-to-human`):

```
set gate.package_budget_exempt for github.com/Knatte18/loomyard/internal/creelcli with budget_sec 400 via lym config gate: TestSmokeTentedCallerReachesReedOnlyThroughTheBroker runs about 310s, since claude.keep_warm_cap accepts no value under 60s, and the tier2 package budget is 60s
```

## Why it is abnormal

The keep-warm path has no test seam, so a test of it cannot fit the tier budget and needs a parent's exemption.
The plan passed its review with a config value that lym refuses, so the conflict surfaced only at implementation.

## What to do

- Give the keep-warm cap a test seam that lets a test shorten it without opening the 60-second floor to configuration.
- Have plan review check a card's config values against the config's own limits.

Provenance: tented-verbs-via-broker/weaver-11-broker-docs-pattern-tmux-a1.md, tented-verbs-via-broker/loom-halt.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - smoke-5s-cap-bounds-tented-join (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
