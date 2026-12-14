---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The line says to put the value of gate.tiers.<tier>.all_targets in place of \"its targets placeholder\" rather than {targets}, since a command may hold {test_targets} instead (internal/gateslot/tiers.go HoldsTargets)."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Scope.Packages holds the name@version specs themselves instead of keeping names with the versions alongside: one field holds what is selected, it still compares by literal, and its one other reader takes only its length. The unverified name@version form was checked against the cargo pkgid-spec reference and cargo-nextest's source, which passes --package to cargo unchanged; no cargo ran here."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Every member claims every target source file, not only one outside its manifest directory: a file under a nested member's directory also lies inside the outer member's, so the narrower test would miss it and needs a path check this form does without."
  - id: F8
    disposition: fixed-differently
    reason: "FlagDiffOnlyNarrowing picks the noun from the hub's scope kind instead of a helper taking it from the caller: it is its own reinterpretation and runs on a rust hub too, so a hub applying both would have got one line saying \"tests\" and one saying \"crates\"."
  - id: F9
    disposition: fixed
---

## What changed

- F1: `docs/rust-hub.md` names `gate.tiers.<tier>.all_targets` and `gate.gates.finalize` in full, and `gate.tiers.<tier>.dir` (self-check).
- F2: `keptPaths` drops a tool path only at the worktree root or at the build root: the tier's dir before cargo runs, the workspace root after.
  New row `AModuleNamedLikeAToolPath_IsSource`, red-checked: with a segment match it failed with `Packages: nil`.
- F3: new way forward in `FlagRustCratesNarrowing`.
  The `narrowedLine` assertion of `TestFlagRustCratesNarrowing` was red-checked against a line without it.
- F4: `internal/gateslot/template.yaml` says the rust scoper narrows, and lists the Cargo workspace crates among the shares.
- F5: members carry a version, and `Targets` renders `--package=<name>@<version>`.
  `rustimpact/doc.go`, `gatecli`'s two comments, `docs/rust-hub.md` and the change description say so and name the remaining bound.
  The tier1 test's wants are updated; it skips here, so they are not red-checked: no cargo on PATH.
- F6: a dependency with no path that names a member makes the edge.
- F7: `owner` became `owners`, which returns every member claiming the file itself and the longest directory claim's member.
  New row `AFileClaimedUnderAnotherMember_SelectsBoth`, red-checked: with the exact-claim branch broken it lost `tools`.
- F6 and F7: new `TestParseMetadata` (tier0, through `export_test.go`) over literal metadata JSON (self-check).
  Red-checked with both broken: it lost the `shapes` edge and the `shapes/shared/x.rs` claim.
- F8: the `diff_only` line says "crates" under the rust scoper; the second want of `RiskPathsAndADiffOnlyTierAreFlagged` is red-checked.
- F9: `TestScope_Targets` is gone, and `TestDeriveChanges` has a `wantTargets` column, red-checked against a broken `Targets`.
- `_lym/landing/summary.md` follows F2, F5, F6 and F7; `lym loom validate-description` passes.

Every `lym gate test --guards` call over the changed packages passed before its commit.

## Self-check

- fix-code-correctness, MEDIUM, the parse halves of F6 and F7 had no test that fails with the defect: fixed.
- fix-code-consistency, LOW, `dir` still named in short form in `docs/rust-hub.md`: fixed.
- fix-code-consistency, LOW, "belongs to its member wherever it lies" read as moving ownership: fixed.
- fix-proposal, LOW, the F8 noun followed the caller instead of the scoper: fixed.

## Disputed

## Deferred

## Rulings
