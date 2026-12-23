# gatecli: share live farm and hub fixtures and fold the tests that repeat a flow

`cut-gatecli-tests` · Task · enhancement, gate, testkit · draft

Depends on: [`farm-skips-run-beside-farm`](design-farm-skips-run-beside-farm.md), [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md)

## Goal

The tests of `internal/gatecli` cost less, with no loss of what they guard.
It is the costliest package of the landing gate: about 110 CPU seconds in tier 2 by its newest cost record of 2026-12-23, with about 2,600 git calls and 2,800 processes,
and 67 seconds on the farm Septim, longer than any other package.
`lym gate report --since <date>` gives today's figures under `package_costs` and `slowest_tests`.

## The change

- Start with a measurement of which tests start the most processes and git calls, and work from the costliest down.
- Build the live farm, the hub and the worktree fixtures once for flows that can share them, instead of once per test.
- Fold narrow tests that repeat a flow into rows of a table over a pure function, or into an existing flow.
- Leave the production code alone, except to move a hard decision out of code that does I/O so that a table test reaches it.
- Replace no real farm, git or process with a recorded or faked one.

## What stays guarded

The rules of `docs/research/test-cut-fault-study.md` hold:

- A narrow test that alone guards a risk stays, or its assertion moves into a kept flow; a record or run state written wrong is such a risk.
- A refusal is judged once per verb that must make it.
  Before you delete a test of a refusal, name the kept test that drives the same refusal through the same verb.
- When a fake loses a field, check every test that set the field.

Where nothing kept covers such a break, add a row or an assertion to an existing flow, never a new narrow test.

## Check

Report the package's test count, processes and git calls before and after.
There is no target in seconds and none in deleted lines.
