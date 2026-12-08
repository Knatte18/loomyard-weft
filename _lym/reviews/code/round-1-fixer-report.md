---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposal flags gate.risk.high_paths only when a tier sets diff_only. F5 makes a high-risk change also stop Finalize's --diff and --tier0-base narrowing, so the key moves a landing with no diff_only tier, and it is flagged under every scoper that derives a share of a diff. Both risk keys are unflagged under an absent, unknown or whole-scope scoper, as proposed."
---

# Fixer report, code round 1

Commits: `2f20bd925` (the findings) and `bb22eedf0` (the self-check's findings).
The last `lym gate test --gate code-burler-fix` passed; `TestVitestJUnitContract` was skipped on this machine because `node` is not on PATH.

## Changes

- **F1.** `narrowTiersByDir` gives a tier without `shared_build` the empty share when the derived share selects no test.
  The unverified fact holds: the dotnet stand-in's tier1 has no `shared_build`, as the red check shows.
- **F3.** `gateslot` exports `TierDiffOnlyLeaf`, `GatesKey` and `ScoperKey`, and `gatecli` takes its constants from them.
  The remaining literals of those two keys in `gateslot/config.go` use them too.
- **F4.** `diffOnlyRisk` ranks a change low only on the `finalize` key.
- **F5.** The wiring is `gateNarrowingTrustedLookup` in `internal/loomcli/roundgate.go`; it now refuses a change `RiskOf` ranks high.
- **F7.** The template, the `lym gate test` help and the `computeScope` doc name the `finalize` low-risk move.
- **F8.** See the frontmatter.
- `_lym/landing/summary.md` follows all of the above, and `lym loom validate-description` passes.

Red checks, each run with its code broken, all failed as expected and passed once restored:

- `TestGateTest_ScopeFlows` (F1): tier1 ran whole where the test wants no tier1 invocation.
- `TestGateTest_ScopeFlows` (F4): the `webster` call ran the narrowed class where the test wants `./...`.
- `TestLandingDeps_VerifyCommandReadsPlanAtCallTime` (F5): the high-risk path was reported trusted.
- `TestFlagDiffOnlyNarrowing` (F8): the `none` scoper row got two flagged lines.

## Self-check

- fix-code-correctness, MEDIUM, `--diff` still runs a `diff_only` tier whole on an empty share: fixed.
  The template, `gatecli/doc.go` and the summary now state this bound.
  The code keeps the computed form's rule, as F1's proposal asked.
- fix-consistency, MEDIUM, `PATTERN-gate-slot.md` lacks the high-risk condition: fixed.
- fix-consistency, LOW, `docs/overview.md` lacks the new `gate.risk` effects: fixed.
- fix-consistency, MEDIUM, "bar the shared_build build" is false under the `go` scoper: fixed.
- fix-proposal, MEDIUM, an empty share on every tier lets a compile break land unbuilt: fixed differently.
  The summary no longer suggests `diff_only` on tier0, and the template states that only a whole or `shared_build` tier catches such a break.
  Not made: keeping the lowest tier whole when no tier would run, since F1 and the entry ask that a slow tier run only when the change reaches its tests.
  The gap stays for a hub whose every landing tier is narrowed and has no `shared_build`.
- fix-affected-set, MEDIUM, `PATTERN-gate-slot.md`: fixed, the same finding as fix-consistency's.
- fix-affected-set, LOW, `docs/overview.md`: fixed, the same finding as fix-consistency's.
- fix-affected-set, LOW, key literals left beside the new constants: fixed differently.
  `gateslot/config.go` is covered; `internal/shedrecipe/entries_gate.go` keeps its `"gates"` literal,
  since importing `gateslot` there fails `TestToldGeometryInvariant_AllowlistOnly`.

## Disputed

## Deferred

## Rulings
