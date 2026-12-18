# Finalize: pass a batch prefix on its probe when it covers the failures

When a batch's landing gate fails, Finalize bisects over prefixes of the chain while holding the parent lock.
Each prefix first ran the chain's failed tests alone, and ran the whole gate as well when those passed.
Every other run queued for that parent waits through each such gate.

A prefix now passes on the probe alone, with no whole gate, when the probed tests are every failure the chain's gate had.
A prefix where the probed tests fail again still fails as before.
`pattern/PATTERN-landing.md` and the package doc of `internal/landingshed` state the new rule.

## Design decisions

- **Coverage is judged against the chain gate's first run, not its rerun.**
  A failed chain gate runs its failed tests once more, and that rerun stops at the first tier that fails again,
  so its log can name only part of the failures.
  The new `onRerun` hook on `verifyGate` hands the first run's failures to the bisection.
- **The whole gate still runs on a prefix when the probe does not cover the chain gate:**
  the probe misses a test the first run failed, or that run also had time budget or cost baseline findings.
- **A prefix that passes on its probe is never gated whole over its own tree.**
  The chain's gate passed the other tests over the whole chain's tree, which holds the later runs' work too.
  A prefix that breaks a test a later run mends can therefore land,
  leaving a commit in the parent's history that fails its gate.
  Gating every prefix shorter than the chain would close this and give up the saving, so the gap is accepted.

## To check by hand

- A passing probe can hold only the lowest failing tier's tests, so a prefix that breaks a higher-tier test
  the chain's gate also failed would land unchecked
  (`gateChainCommit` in `internal/landingshed/finalize_batch.go`).
  The diff guards this with `testsProbe.coversGate`; check that the guard holds.
- The Bisection bullet in `pattern/PATTERN-landing.md` must match the rule the code holds.
  The diff rewrites it.
- A probe pass takes the chain tip tree's pass of every other test as the prefix tree's pass
  (`gateChainCommit` in `internal/landingshed/finalize_batch.go`).
  This is the accepted gap under Design decisions.

## Merge danger

**Door:** two-way
**Blast radius:** landing
