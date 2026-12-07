---
dispositions:
  - id: F7
    disposition: disputed
    ground: premise false
    rebuttal: "The guard does not report HasGateWaits. It passes on the unchanged tree, and it fails on an allowlist entry that matches no unreachable function, so the entry the fix proposes would turn a passing guard red."
    evidence:
      - cmd/lym/testonlycode_linux_test.go:103
      - cmd/lym/testonlycode_linux_test.go:146
      - cmd/lym/testonlycode_linux_test.go:170
      - pattern/PATTERN-test-only-code.md:7
      - pattern/PATTERN-test-only-code.md:24
      - internal/shuttleengine/run.go:115
---

# Round 2 fixer report

## Changes

Nothing fixed.
No file changed and no commit made.

## Disputed

### F7 — premise false

The finding rests on the guard reporting `Runner.HasGateWaits`, which the review marked as unverified.
I ran the guard on the unchanged tree at `a1c7cfd5c`:
`lym gate test --gate upkeep ./cmd/lym -- -run TestTestOnlyCode`.
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` ran and passed (tier1 guard, 3 passed, 0 failed, 0 skipped).
Log: `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261207T141409Z-tier1-612783.log`.

So the guard's rapid type analysis counts `HasGateWaits` as reachable from a main package,
which is how `PATTERN-test-only-code` says its rule is enforced.
An allowlist entry for it would match no unreachable function, and `allowed.RequireNoStale` would fail the guard.
`Runner.HasReplyProbe` has the same shape, has no entry and passes the same run.

It is true that only tests call `HasGateWaits` directly.
The wiring tests read the Runner's unexported `gateWaits` field through it, so it stays where it is.

## Self-check

No fork reported a finding; all four lenses returned a report.

## Deferred

None.

## Rulings

None.
