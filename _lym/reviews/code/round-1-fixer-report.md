---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The line-76 comment is deleted rather than reworded, since the proposed wording only restated the flag; the runDotnet doc keeps the proposed csc runtimeconfig fact and adds why the variable is set."
  - id: F3
    disposition: fixed
---

## Changes

- F2, `cmd/lym/csharpfixtures_integration_test.go`, commits `1e0661ed5` and `53948e18b`:
  - removed the comment that claimed one build node prevents a node per processor;
    the proposed replacement, a cap of one MSBuild node, was not kept because it only restated `-maxcpucount:1`;
  - `runDotnet`'s doc comment drops the claim that the compile stays under the memory limit,
    states that the SDK's csc runtimeconfig asks for the server collector,
    and says the variable runs each .NET process under the leaner workstation collector because its memory counts toward the test binary's limit.
- F3, `_lym/landing/summary.md`: `## Cause` now holds the farm kill-line figures and the review's 12-processor measurements.
  The claims that the compile's share grew with the host and that the change keeps it under the limit are gone.
  Title and design decisions no longer call the two settings a memory bound.
  `lym loom validate-description` passes.
- The kill-line figures were read in the three gate logs the review names.
  The host measurements are the review's and were not re-run.
- No test was added or had an assertion changed, so no red check applies.
- `lym gate test --guards ./cmd/lym` exited 0 before each commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, description still says the settings bound the compile: fixed.
- fix-code-consistency, LOW, "no measured run shows a change" against the 3 MB saving: fixed, the sentence now speaks of the compile's peak.
- fix-proposal, MEDIUM, title and design line claim a bound: fixed, merged with the consistency MEDIUM.
- fix-proposal, LOW, line-76 comment restates the flag and the doc lacks the reason: fixed.
- fix-proposal, LOW, "does not bring the farm's tree under the limit" is unmeasured: fixed.

## Disputed

## Deferred

## Rulings
