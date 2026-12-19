# Cut internal/gatecli test time to the 60 s package budget

`gatecli-test-cost-cut` · Task · enhancement, gate, testkit · draft

Depends on: [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md), [`gate-report-slowest-tests`](design-gate-report-slowest-tests.md)

## Goal

Bring `internal/gatecli`'s tests under the 60 s package budget, as 617043b77 and 4bdfda73c did for `internal/fabricengine`:
find the tests that repeat a costly step, such as a hub build, a gate call or a tenter start,
share that step once per test binary or fold the repeating subtests into one broad test.

## Measure

Start from `lym gate report`'s slowest tests and `package_costs` for the package,
and state the before and after figures in the change description.

## Limits

- Every test keeps what it proves; nothing replaced by recorded behaviour.
- Fewer, broader tests; add no test function.
