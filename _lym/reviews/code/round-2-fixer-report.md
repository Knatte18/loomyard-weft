---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added the two proposed phrases, and went further because the same search found more host-property skips: the tiocsti, old-git, reftable, npm-cache and cargo-nextest reasons. Five skip sites now print their reason last, since the counter reads only a skipped test's last line."
  - id: F2
    disposition: fixed
---

## Changes

- `f378d32b9` (F1): `missingCapabilitySkip` matches the `/proc` children, dpkg status, `legacy_tiocsti`, old-git and reftable reasons.
  The doc comment in `counters.go`, `farmdoc.go`, `docs/gate-farm.md` and `TestCounters` name them.
- `c71ef98ab` (self-check): the pattern also matches the two npm local cache reasons and `cargo-nextest is not installed`.
  The tiocsti, reftable, vitest, nextest and npm-lock skips log their command output first and end on the reason.
- F2: the `## Cost` section of `_lym/landing/summary.md` states a projection from call `1797452787313008557-815929`, as the ruling asks.
  `lym loom validate-description` passed.

Red checks of `TestCounters` (tier0), each restored to a clean tree:

- With the five alternatives of `f378d32b9` removed, it failed with rows `TestS` to `TestW` missing from `ToolSkips()`.
- With the three alternatives of `c71ef98ab` removed, it failed with rows `TestX` to `TestZ` missing.

The `lym gate test --guards` call over the changed packages passed.

A tier1 run of the edited tests passed on this machine after the farm run skipped three of them:
the local rerun picked them up.
`TestNextestJUnitContract` still skips here, since this machine has no `cargo` on PATH.
The `legacy_tiocsti` skip path did not run, so it is not verified against a host that has the setting on.

The opening section of the landing summary still names only the three phrases of the first commit.
The review noted this and did not raise it, so it is unchanged.

## Self-check

- fix-code-correctness, MEDIUM, `legacy_tiocsti` alternative never matches the real multi-line skip: fixed (the skip prints the reason last).
- fix-code-correctness, MEDIUM, reftable alternative misses the multi-line git error: fixed (same way).
- fix-code-consistency, LOW, three npm-cache and nextest skips unmatched: fixed.
- fix-proposal, MEDIUM, `legacy_tiocsti` alternative: fixed, merged with the correctness finding.
- fix-proposal, MEDIUM, reftable alternative: fixed, merged with the correctness finding.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this session.
The ruling on the earlier round's Cost finding is carried out under F2.
