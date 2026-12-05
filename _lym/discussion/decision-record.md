## Goal

```markdown
## Why

`area-seccomp-core` lands without proof that the area holds: Neve ran kernel 7.0 without Landlock ABI 9,
so `TestArea` and every other test that boots an area skipped, and `lym area start` refuses on such a kernel.

## What

Once the operator has booted a kernel with Landlock ABI 9 on Neve:

- Run the probe `docs/research/platform/landlock-resolve-unix-probe/main.go` and record its result.
- Run every area test that skips below ABI 9, `TestArea` included, through the gate's tiers on Neve, and see none skip for the kernel.
- Boot an area with `lym area start` on this hub and check by hand that its connect barrier and socket grants hold as the decision record says.
- Fix every fault the runs show, each with a test that failed before the fix.

Where the probe shows ABI 9 behaving other than the decision record assumes, stop and put the difference to the operator before changing the design.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Proof runs allowed

Decision: The writer runs the tier2 TestArea and tier3 TestAreaEngineSessions tests in ./internal/areacli; the by-hand area start on the live LYMHUB hub is skipped and left to the operator.

Rationale: Booting the live hub's server inside an area while orch and agents run on it risks the hub; the two package tests prove ABI 9 behaviour.

### Added after Discussion (parent, 2026-12-05): Landlock only in a child process

Decision: Every test or probe that applies Landlock applies it only in a child process it starts itself, such as the area launcher or a small helper binary, never in the go test process or in any process of the live LYMHUB hub. No lym area start on this hub. Fixes stay within the Stage 1 area code in internal/areaengine and internal/areacli; nothing outside them starts restricting itself.

Rationale: Operator 2026-12-05: Landlock is new on Neve (kernel 7.3) and its behaviour is not yet known; it is to be proven in a closed area with a small binary first, so a wrong ruleset cannot lock down lym.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - F4 (class decision, severity LOW, open in rounds 1)
  - missing-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
  - product-fix-outside-named-packages (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
