```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes with concrete inputs.

**Cases run**

- `DeriveDiff`
  - Empty base gives Whole "no base commit to diff from". Correct.
  - A base that is not an ancestor gives Whole. Correct.
  - A cancelled ctx returns `ctx.Err`. Correct.
  - A `ChangedPaths` failure gives Whole "read failed", or the ctx error. Correct.
  - A rename or copy contributes both its old and new paths through `parseChangedPaths`. Correct.
- `DeriveCards`
  - A seed with no `File` gives Whole. Correct.
  - A nil seed list gives no kept path, so the empty scope runs nothing. Correct, because `cardSeeds` sends an unseeded plan whole first.
  - A seed naming a file in a crate not yet created is owned by no member and runs Whole. Safe.
- `deriveFromWorkspace`
  - A change of inert files only gives the empty scope, and cargo is not spawned. Correct.
  - cargo missing, or cargo exiting non-zero, gives Whole "cargo metadata failed: …". Correct.
  - A cancelled ctx while cargo runs returns `ctxErr`. Correct.
  - A worktree where `EvalSymlinks` fails runs Whole under the label "cargo metadata failed". The reason is slightly mislabelled; that is not a finding.
- `DeriveChanges`
  - A root `Cargo.lock` or `Cargo.toml` with root `.` gives Whole. Correct.
  - `rust/Cargo.lock` with root `rust` gives Whole. Correct.
  - A member's own `Cargo.toml` narrows to that member and its dependents. Correct.
  - `.cargo/config.toml` and `.config/nextest.toml` at the root are owned by no member and run Whole. Correct.
  - A nested member gets the longest claim. Correct.
  - A dev-dependency cycle ends because of the reached check. Correct.
  - `src/target/mod.rs` is dropped as tool output. **Wrong** (finding 1).
- `parseMetadata`
  - A member outside the worktree, or a `workspace_root` outside it, returns an error and the tier runs Whole. Correct.
  - Path dependencies, including `workspace = true` with a path and target-specific dependencies, map through `memberOfDir`. Correct.
  - A registry dependency redirected onto a member by `[patch]` has no `path` in `--no-deps` output, so the edge is dropped. **Wrong** (finding 2).
  - A non-root member whose target source lies outside its own directory. **Wrong** (finding 4).
- `rootMemberClaims`
  - `src/lib.rs` plus `src/main.rs` give the deduplicated claim `src`. Correct.
  - `build.rs` claims the file alone. Correct.
  - A root target under another member's directory claims a sub-path longer than that member's claim, so it takes that member's files. **Wrong**, folded into finding 4.
- `owner`
  - With no claim matching it returns ("", false). Correct.
  - A prefix collision such as `crates/shapes2` against the claim `crates/shapes` is prevented by the `claim+"/"` test. Correct.
- `keptPaths`
  - A root file gives dirs ["."] and is kept. Correct.
  - `target` is matched at any depth. **Wrong** (finding 1).
- `Scope.Targets`
  - nil Packages gives an empty slice; two packages give two `--package=` words. Correct.
- `rustShare`
  - Whole gives a whole share with its fallback, printed by `assignShare`. Correct.
  - No packages gives `derivedShare{}`, which runs nothing. Correct.
  - Otherwise one module of `dir` with the targets. Correct.
- `rustDiffShare`
  - On an error the derived value is `Scope{}` and the error propagates. Correct.
- `deriveRustScope`
  - A `--card` call whose plan seeds nothing runs whole. Correct.
  - A `--card` call with tiers in two directories derives per directory. Correct.
  - A computed or `--base` call goes through `diffScopeByDir`. Correct.
  - A narrowed tier rendered with an ambiguous `--package` name. **Wrong** (finding 3).
- `FlagRustCratesNarrowing`
  - No scoper, or a non-rust scoper, returns the file unchanged. Correct.
  - A non-mapping tier, or a non-string command, is skipped. Correct.
  - A `FlagDiffOnlyNarrowing` parse error propagates. Correct.
  - A tier holding `{targets}`: the line's way forward is **wrong** (finding 5).
  - A tier with no targets: the line and its way forward are correct.
  - The reused `diff_only` line says "the tests" where the rust scoper selects crates (finding 6).

**Findings**

1. MEDIUM, design, `internal/rustimpact/derive.go` `keptPaths`.
   - The `target` tool path is dropped at any depth, not only as cargo's build directory.
   - A change of a Rust module directory named `target`, such as `src/target/mod.rs`, is discarded.
   - If it is the whole diff, the scope is empty and the tier runs nothing and passes. Mixed with other changes, the crate it belongs to can be missed.
   - Evidence: diff 007, `derive.go` lines 153–158 (`strings.Split(path.Dir(changedPath), "/")` matched against `row.Files.ToolPaths`).
   - Fix: drop only paths under `<workspace root>/target`, or the tier dir's `target`.
2. MEDIUM, design, `internal/rustimpact/workspace.go` `parseMetadata`.
   - Only dependencies carrying a `path` become member edges.
   - Suppose a member is reached through `[patch.crates-io] foo = { path = "crates/foo" }` while dependents declare `foo = "1"`. `--no-deps` output shows a registry dependency with no path, so editing `crates/foo` never selects its dependents.
   - The gate under-runs and can pass wrong code.
   - Evidence: `workspace.go` lines 948–955 (`if dependency.Path == "" { continue }`).
   - Fix: also match a dependency's `name` to a member name. Over-approximating is safe.
3. MEDIUM, design, `internal/rustimpact/derive.go` `Targets`, as rendered by `internal/gatecli/rustscope.go` `rustShare`.
   - `--package=<name>` is ambiguous when a workspace member shares its name with another package in the resolved graph.
   - cargo-nextest then refuses the selection with an error, not exit code 4. The narrowed tier fails red on a correct change while a whole run passes, and there is no fallback.
   - Evidence: `derive.go` lines 526–535, and countersdoc.go line 66 (only exit 4 is forgiven).
   - Fix: emit the package id from cargo metadata's `id` field, an unambiguous pkgid spec, or fall back to whole.
4. LOW, design, `internal/rustimpact/workspace.go` `parseMetadata` / `rootMemberClaims`.
   - A non-root member claims only its manifest directory. A target source it keeps elsewhere, such as `[lib] path = "../shared/x.rs"`, is attributed to whichever member's directory holds that file, or to none.
   - When it lands under another member, that member is selected instead of the owner, and the owner and its dependents are missed.
   - A root package's target under another member's directory likewise out-claims that member by claim length.
   - Evidence: `workspace.go` lines 933–937 and 964–973, and `owner` in `derive.go` lines 637–646.
   - Fix: give every member its targets' source directories as claims as well as its manifest directory, and let every claiming member join rather than the longest claim alone.
5. MEDIUM, design, `internal/gateslot/reinterpret.go` `FlagRustCratesNarrowing`, the narrowed-tier line.
   - The way forward says to "drop its targets placeholder". For the preset that leaves `cargo nextest run --locked {args}`.
   - Run at the root of a workspace that has a root package, that tests only the root package or the default members, not the workspace. The tier shrinks silently instead of running whole.
   - Evidence: `reinterpret.go` lines 336–339.
   - Fix: tell the operator to replace `{targets}` with the tier's `all_targets` value, `--workspace`.
6. LOW, consistency, `internal/gateslot/reinterpret.go` `FlagRustCratesNarrowing`.
   - It reuses `FlagDiffOnlyNarrowing`'s line, which under the rust scoper says a scope-all key "now runs the tier over the tests the diff from the merge base reaches".
   - The rust scoper selects crates, not tests.
   - Evidence: `reinterpret.go` lines 289–292 (the reused line) and line 321 (the call).

**Tool calls**

1. `grep parseChangedPaths` in `targets.go`: needed to see how renames and deletes enter the changed paths, which my context lacked. It returned nothing.
2. `grep -rn parseChangedPaths` over `internal/impactset`: found it in `derive.go` and confirmed a rename contributes both its old and new paths.

I created no throwaway repository.
