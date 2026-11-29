```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads, calls or describes it, then whether that member is still correct.

**Change 1: the `gateslot.FinalizeGateKey` constant, used in `goReadGates` and `openGreen`.**
- `landingRowDeps` (`internal/shedrecipe/entries_simple.go:41`) derives `finalize` by lower-casing the row name. It doesn't use the constant, but it lands on the same value. Covered.
- `landingshed` `verifyGate.key` → `gateCallSource` → `cfg.GateCall(key)` renders `lym gate test --wait --gate finalize`, so the key reaches `openGreen` through the `--gate` request (`internal/loomcli/landingdeps_verify_test.go:73`, `internal/loomcli/wiring_darn_test.go:37`). Covered.
- The batch gate (`internal/landingshed/finalize_batch.go:303`) builds `newBatchGate(fz.deps)` with the leader's `GateKey`, so it goes the same way. Covered.
- Recipes: `engine: Finalize` rows exist in darn, jacquard, sampler, hardener and pawl. None of them sets `gate_key`. motif, raddle and arras have no Finalize row. The change description's list of run kinds holds.
- Other `"finalize"` string literals:
  - `FixerModeFinalize` in `internal/landingshed/fixer.go:27` is a different concept.
  - The rest are test fixtures and `internal/testkit/envkit/envkit.go:352`, a test kit.
  - Not a convention violation.
- The `goReadGates` order is unchanged. Covered.

**Change 2: a `--gate finalize` call takes no inert-history carry (`exactTreeOnly` in `carriesOverInert`).**
- `gatecli/doc.go` `# Inert paths` is updated. Covered.
- `docs/dotnet-hub.md:115-116` says "a whole gate carries a tier over history that changed only inert files". That is no longer true for the Finalize key. **Not updated → finding.**
- `docs/dotnet-hub.md:141-144`:
  - "Finalize carries that run from the green record when no commit landed between" still holds under exact-tree reuse.
  - "...the Parent-Align and Finalize gates run no tier" comes from the `allScope` inert-only empty scope, which the diff doesn't touch.
  - Both still correct.
- `pattern/PATTERN-gate-slot.md:32-37` (Gate carry) lists the tiers that are never skipped and says the record holds the entries an inert-only carry writes. Neither sentence is made false. The entry wasn't declared changed. Covered.
- `docs/overview.md:1001` and `internal/gateslot/template.yaml:18,52` describe the inert scope, not the carry. Unaffected.
- Tests that asserted a Finalize inert carry:
  - The held-tests row (`scopes_integration_test.go:1174-1178`) moves to `parent-align` with the same assertions. That is no loosened check.
  - `test_integration_test.go:886-901` (a second `--gate finalize` call on the same tree is carried) still holds.
  - `scopes_integration_test.go:933-990` (inert-only scope empty under `--gate finalize`) isn't affected by the carry.
  - Covered.

**Change 3: the `greenRun.exactTreeOnly` field.** Its only reader is `carriesOverInert`. `subtract`'s `covered` lookup and `diffBaseGroups`'s `newestWholeAncestor` base (`scope.go:566-568`) don't read it. Whether that is correct belongs to the correctness and holistic review, not this lens.

**Commit messages:** `4ae6349d0` carries `Root-Cause:` naming `carriesOverInert` ignoring the gate key, and the diff touches that site. There is no `Pattern-Departure:` and none is needed. No `Loosened-Check:` is needed.

**Declared PATTERN changes:** none are declared, so nothing to check.

Findings:

1. **MEDIUM** | design | `docs/dotnet-hub.md:115-116` | The hub doc's `## Inert paths` section still says a whole gate carries a tier over inert-only history for every key, but a `--gate finalize` call now never does. The doc should say Finalize's gate reuses only a pass of the exact tree. Evidence: `docs/dotnet-hub.md:116` ("and a whole gate carries a tier over history that changed only inert files") against `internal/gatecli/green.go:472` (`if g.exactTreeOnly || ...`).

Out of lens, for the handler: an entry that `recordInertCarried` (`green.go:492-500`) writes for the current tree during a non-finalize call is later matched by `covered` in a `--gate finalize` call (`green.go:420`). That entry stands on the ancestor's runs, which bears on the doc claim at `doc.go`'s new line "never stands on a pass of another tree".

Tool calls:
1. Searched for `"finalize"` literals and `--gate finalize` tests in Go, to find readers of the key; the manifest held none.
2. Listed md and yaml files that mention "inert", to find docs describing the carry.
3. Checked the Finalize rows of each recipe for `gate_key`; my earlier grep didn't isolate the Finalize rows.
4. Grepped the "inert" lines in `PATTERN-gate-slot.md`, `overview.md`, `dotnet-hub.md` and `template.yaml`, to get their wording.
5. Read `dotnet-hub.md:106-145`, `PATTERN-gate-slot.md:28-42` and `overview.md:996-1004` in context, to judge whether each is now stale.
6. Listed which recipes hold an `engine: Finalize` row, to confirm the run-kind list; arras was unchecked until then.
