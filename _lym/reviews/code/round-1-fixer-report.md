---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- **F1** (commit `539c694e5`): the folded dotnet step in `TestGateTest_ScopeFlows` restores the seed text of `cs/Lib/Circle.cs` before its `--card` call, with the proposed comment.
  The fact the review left unverified, that the step fails with the card branch broken, holds:
  with the card branch of `dotnetScope` disabled, the `--tier 1` run of this step failed at `scopes_integration_test.go:281` with `tier invocations = []`.
  With the branch restored, `TestGateTest_ScopeFlows` passed.
- **F3** (commit `5431154e8`): the outcome line in `docs/research/README.md` is broken after its semicolon.

Both commits passed `lym gate test --guards`, F1 with `./internal/gatecli` as target and F3 with none.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
