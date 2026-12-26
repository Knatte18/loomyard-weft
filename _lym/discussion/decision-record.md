## Goal

```markdown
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

## Findings and scope (orch, 2026-12-26)

The issue comes from a .NET hub, whose tier 3 holds slow tests and drives no billed LLM session.
lym treats tier 3 as the billed tier in every hub:
`gateslot.BilledTier` is a constant, and `contracts/stencils/darn/darn-fragment-make-change-gated.md` tells a run to ask for the operator's leave before any `tier3` test.
No code found on `main` refuses the filter-only call itself; `tmuxTierRefusal` in `internal/gatecli/run.go` is for another tier.
Find first what gave the refusal, in the gate, the shell guard or the texts a run reads.

The work:

- Let a hub's config say whether its tier 3 is billed. A hub that says nothing keeps today's rules.
- Where tier 3 is not billed, a run's agent may run one test there, named in full by the filter, with no leave from its parent.
  A call that names no test, or several, stays refused for a run's agent, with a refusal that names the one-test form.
- Where tier 3 is billed nothing changes: running it stays the operator's call.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - accepted-one-test-call-runs-many (class design, severity MEDIUM, open in rounds 1)
  - card-fixer-told-refused-calls (class consistency, severity MEDIUM, open in rounds 1)
  - gate-carry-rule-stale-on-billed-tier (class consistency, severity MEDIUM, open in rounds 1)
  - one-test-call-can-run-no-test (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
