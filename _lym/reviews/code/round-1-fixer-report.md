---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (`17b557f68`): `readyHome` in `internal/shuttleengine/codexengine/codexengine.go` adds the agent cache root only when `filepath.EvalSymlinks` succeeds, and the `errors` import is gone.
  `TestPrepare_ExpandsHomeInWritableRoots` gained a self-link assertion.
  Red check: run before the code change, it failed at `prepare_test.go:346` with `EvalSymlinks: too many links`.
- **F2** (`5614a8c6b`): the agent-cache grant's comment in `internal/tenting/agentpolicy/grants.yaml` now says a Go hub's tented start sets `GOTOOLCHAIN=local`.
  `TestAgentPolicy_MatchesTenterLymAgentTestData` passed in tier 1.
- **F3** (`42ef2c62b`): an empty commit carrying one `Loosened-Check` trailer for each of the five hub tests.
  The cited refusal was read in tenter v0.16.0 `cli/command.go`.
- **F4** (`8b56ff53f`): the agent cache sentence in `internal/shuttleengine/doc.go` is replaced with the proposed line.

The `--guards` gate calls for F1, F2 and F4 named their packages and passed.
Each reported that explicit targets run no test of the other packages the change reaches, since the branch diff does not narrow (`go.mod` changed).

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  Its note that the F2 gate had not shown the policy-copy test running is answered by the tier 1 run above.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
