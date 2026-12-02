## Goal

```markdown
## Seen (2026-12-02)

Since the farm took gate runs on 2026-12-02, the median tier run took:

| Tier | Neve | Septim |
|---|---|---|
| tier0 | 4 s | 13 s |
| tier1 | 15 s | 13 s, 2 s of it transfer |

A farm run of a small tier gains nothing, and a tier1 package that reads the machine's Claude account registry,
such as `internal/battencli`, fails on the farm, whose user registers no account.
`farmRoute` in `internal/gatecli/farmroute.go` sends every `go-json` tier without a shared build or memory cap;
no gate setting keeps one tier on this machine.

## Idea

A gate tier key, such as `farm: false`, keeps that tier's runs on the caller's machine whatever `beam.gate_host` says;
`--host farm` still sends it.
This hub sets it on tier0 and tier1, so only tier2 and above go to the farm.

## Operator decision (2026-12-02)

Tier1 does not run on the farm.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - hub-gate-yaml-farm-false-not-set (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
