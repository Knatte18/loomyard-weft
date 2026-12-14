```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions** (the record holds the decision record alone, with no `Added after Discussion` entries and an empty `## Rulings`):
- G1: Scope a Rust tier run to the crates a change touches and those depending on them, read from `cargo metadata`.
- G2: Add a scope kind in `internal/gatecli/scopekind.go` and name it in the `rust` row.
- G3: Update the Rust preset's tier command to take the targets.
- G4: Update `docs/rust-hub.md`.
- Out of scope: glyph-based scoping, and any glyph alphabet on the row.

**Per change**
- C1, `internal/rustimpact` (`derive.go`, `workspace.go`, `doc.go`, `fixture_test.go`, `testmain_test.go`, `derive_test.go`, `workspace_integration_test.go`) → G1.
- C2, `langtable.ScopeRustCrates`, `scopeKindNames` and `languages.yaml` `scope: rust-crates` → G2. The `langtable_test.go` row update and the `AnUndeclaredScopeKind` swap to `zig-modules` are forced by C2.
- C3, `gatecli/rustscope.go` and the `scopeKinds` entry → G2 and G1. The comments in `gatecli/scope.go` and the `gatecli/doc.go` paragraph are forced by C3.
- C4, the preset's tier0 `cargo nextest run --locked {targets} {args}` with `all_targets: "--workspace"`, and the `languages.yaml` comment → G3. The `configcli/preset_test.go` expectation is forced by C4.
- C5, `docs/rust-hub.md` → G4.
- C6, the scope row in `docs/languages.md` and the package tree and scoper sentence in `docs/overview.md` → forced by C1 and C2, since both docs list the scope kinds and packages.
- C7, `gateslot.FlagRustCratesNarrowing`, the new `keynames.go` constants, the `configreg` registration and the tests in `reinterpret_test.go` and `configreg_test.go` → forced by C2. The `gate.scoper: rust` value changes meaning, and PATTERN-config-layers says "a meaning change ships a reinterpretation".
- C8, the `diffShare: rustDiffShare` entry, which lets `diff_only` tiers and low-risk `finalize` calls narrow → G1. Every narrowing scope kind gets this generic narrowing through `diffShare`, so it is part of building the kind, not extra scope.

**Per decision**
- G1 → C1, C3, C8.
- G2 → C2, C3.
- G3 → C4.
- G4 → C5.
- Out of scope: the diff respects it. The rust row still names no glyph alphabet, and nothing touches quarry or the plan glyph code (`languages.yaml` rust `plan:` block unchanged).

**Findings**
None. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none, since the inherited context held the decision record, the diff and the commit log.
