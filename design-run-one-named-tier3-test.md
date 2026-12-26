# Gate refuses a run session's tier 3 call that names one test

`run-one-named-tier3-test` · Note · enhancement, gate

Imported from [issue #561](https://github.com/Knatte18/loomyard/issues/561).

## What happens

A run session cannot run one named tier 3 test.
`lym gate test --tier 3 -- --filter FullyQualifiedName=<one test>` is refused from a run's agents,
and the form with a project target is refused because tier 3 takes no `{targets}`.
Only the prime's session can make the filter-only call.

## Why it matters

The repository's rules ask a run to run one scorecard test alone, filtered to its full name, once, when a change moves a pin whose value is unknown.
Under the refusal the run must stop and ask its orch, which spawns a subagent to run each test and mails the outputs back.
Each such round trip held a run for tens of minutes and put test work on the orch.

## Wanted

Admit a tier 3 call from a run session when its filter names exactly one fully qualified test,
and keep refusing a tier 3 call that names no test or several.
