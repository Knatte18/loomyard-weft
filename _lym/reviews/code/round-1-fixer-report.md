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

# Round 1 fixer-report

## Changes

- F1 (`6589a9137`, `111668726`): `HermeticGitEnv` unsets an inherited `GIT_CONFIG_PARAMETERS`.
  The new `dropProtocolKeysFromConfigEnvList` removes the `protocol.*` entries from a `GIT_CONFIG_COUNT` list and renumbers the rest.
  The comment above the unset says why.
  A gate finding on a wrapped line in that comment is repaired in `111668726`, a comment-only change.
- F2 (`af1b52eb6`, `1c3373bf3`): the new `InheritedOverridesAreCleared` row re-executes the test binary with the three overrides set.
  Beyond the proposal, it also passes a non-protocol list entry that the helper must still read, which pins the keep-and-renumber half of F1.
  It also requires the helper's `HTTPIsRefused` pass line, since a filter that matches no row exits 0.
- F3 (`73b4c3328`): the `PATTERN-test-isolation` bullet now gives both transports the same ways to widen them.
- F4 (not committed, run record): `_lym/landing/summary.md` has both claims corrected.
  It also now describes F1's clearing and F2's row.

`lym gate test --tier 1 ./internal/gitkit` passed after the last change.
No test was run against the unfixed code, so that the new row fails there rests on reading the code.

## Self-check

- fix-consistency, MEDIUM (the test's doc comment said all other command-scope config is kept): fixed as proposed, `1c3373bf3`.
- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

The fix-affected-set lens also noted test comments outside this change that still say `connection refused` for the loopback URL,
such as `internal/fabricengine/landing_integration_test.go:58`.
No finding covers them, so they are unchanged.

## Disputed

None.

## Deferred

None.

## Rulings

None.
