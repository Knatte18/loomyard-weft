## Goal

````markdown
Three gate outputs leave an agent guessing, and each costs an extra run to work out.

## 1. Cost finding names no baseline (issue #519)

`lym gate test --tier 1` reported `cmd/lym` at about four times its CPU baseline, with every test passing.
From the fixer's note:

> The finding does not say what the baseline was measured on or whether the parent tip shows the same cost, so telling the change's share from an existing rise took an extra run with one line removed, and the cause is still unknown.

State in the cost budget finding where and on what the baseline was measured (commit, host class),
and the parent tip's cost for the same package when recorded, or the way to get it.

## 2. Tier 3 hides a passing test's output and its target rule (issue #516)

From an agent note:

```
The tier3 command prints only a passing test's summary line, not its `TestContext.Out` rows,
so the first run (C1 on Wemod) passed with no readings, and the leave allowed it once.
Adding `--logger "console;verbosity=detailed"` after `--` fixed the seven later runs.
Also, `lym gate test --tier 3 NORCE.Models.Tests.Slow -- --filter ...` is refused because tier3 takes no targets; the filter alone selects the test.
```

Name in the `lym gate test` help, or in the tier 3 refusal, that a passing test's output rows need a verbose console logger after `--`,
and that tier 3 takes a filter after `--` and no targets.
Consider a flag that shows passing tests' output, so the agent need not know the logger syntax.

## 3. validate-plan falls back silently when no gate slot frees (issue #532)

"`lym loom validate-plan` could not get a gate slot within its one-minute wait on two tries and fell back to the import-path scan for caller-uncovered."
On a busy hub the plan is judged by the weaker scan, and a retry hits the same limit.
Queue for the slot longer, or run the check without a gate slot, and make the result say clearly when it is the weaker one.

Provenance: lym-idle-process-memory/burler-code-r1.md, scorecard-pins-at-speed-head/Darn-Write.md, test-cut-cli-misc/burler-plan-r1.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - one-counts-source-for-four-counts (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
