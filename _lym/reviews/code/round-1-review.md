---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/rust-hub.md:30
    summary: The new scoper prose names two config keys in short form, `all_targets` (line 30) and the `finalize` key (line 40), against PATTERN-config-key-names.
    fix: "In docs/rust-hub.md line 30, replace \"a whole run takes its `all_targets`, `--workspace`\" with \"a whole run takes `gate.tiers.<tier>.all_targets`, `--workspace`\". In line 40, replace \"every tier of the `finalize` key\" with \"every tier of `gate.gates.finalize`\"."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/rustimpact/derive.go:153
    summary: keptPaths drops a changed path when any directory on it is named `target`, so a change to a Rust module directory such as `src/target/mod.rs` is discarded; alone it leaves the empty scope and the tier runs nothing and passes.
    fix: "In internal/rustimpact/derive.go keptPaths, drop a path only when a row tool path is its first segment relative to the worktree root or to the tier's dir (cargo writes its build directory at the workspace root, where the tier runs): pass dir into keptPaths from deriveFromWorkspace and DeriveChanges's callers, and test `strings.HasPrefix(rel, toolPath+\"/\")` for rel the path itself and, when dir is not \".\", the path with the `dir+\"/\"` prefix cut. DeriveChanges takes no dir today; either add the parameter or, there, test against `workspace.Root` the same way. Add a row to TestDeriveChanges: changed `src/target/mod.rs` with the hand-built workspace wants `Scope{Packages: []string{\"app\"}}`. Unverified: that every caller of DeriveChanges can supply the directory; the one production caller is deriveFromWorkspace."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/reinterpret.go:343
    summary: The way forward for a tier that takes targets says to drop its targets placeholder, which leaves `cargo nextest run --locked {args}`; at a workspace root holding a root package that tests only the root package or the default members, so the tier silently shrinks instead of running whole.
    fix: "In internal/gateslot/reinterpret.go FlagRustCratesNarrowing, reword the narrowed line's way forward to: \"way forward: when the tier should run whole, put the value of <all_targets key> in place of {targets} in the command with `lym config gate` from the prime\", rendering the key with keyName(tiersKey+\".\"+name+\".\"+tierAllTargetsLeaf) as the whole line already does. Update narrowedLine in TestFlagRustCratesNarrowing (internal/gateslot/reinterpret_test.go) to the new wording."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:56
    summary: The gate config template still says the rust scoper runs every tier whole, at line 56 (`gate.scoper`) and at line 19 (`gate.tiers.<tier>.diff_only` runs whole under the none or rust scoper); both are now false.
    fix: "In internal/gateslot/template.yaml line 56, change \"rust and none run every tier whole and leave red-first unjudged\" to \"rust derives the Cargo workspace crates a change reaches and the crates depending on them, and none runs every tier whole; rust and none leave red-first unjudged\". In line 19, change \"such a call runs it whole under the none or rust scoper\" to \"such a call runs it whole under the none scoper\", and in the same line's list of what the share is (\"the impacted Go packages, or the test projects and classes or test files the change reaches\") add \"or the Cargo workspace crates\"."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/rustimpact/derive.go:32
    summary: A `--package=<name>` word is ambiguous when a workspace member shares its name with another package of the resolved graph; cargo-nextest then exits with an error, not exit 4, so a narrowed tier fails a correct change that a whole run passes, and docs/rust-hub.md does not name the bound.
    fix: "Select each crate by name and version: add `Version string `json:\"version\"`` to cargoPackage in internal/rustimpact/workspace.go, carry it on Member, and make Scope.Targets render `--package=<name>@<version>` (keep Scope.Packages the sorted names, and add the versions alongside, e.g. a Versions map or a sorted []Member slice, so DeriveChanges's result still compares by literal in TestDeriveChanges). Update TestScope_Targets's want to the `name@version` words and the rustimpact/doc.go and docs/rust-hub.md sentences that say `--package=<name>`. Then add to the Bound paragraph of docs/rust-hub.md and of internal/rustimpact/doc.go that a member sharing both name and version with another package of the graph makes cargo refuse the selection. Unverified: that cargo-nextest's --package accepts the `name@version` pkgid form; this machine has no cargo to check it."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/rustimpact/workspace.go:130
    summary: Only dependencies carrying a path become member edges, so a member that dependents reach through a registry requirement redirected by `[patch]` onto its path never selects those dependents when it changes.
    fix: "In internal/rustimpact/workspace.go, add `Name string `json:\"name\"`` to cargoDependency, build a set of member names beside memberOfDir in parseMetadata, and when a dependency has no path but its Name is a member name, add that member to member.Dependencies (once, as the path branch does). Over-selecting a same-named registry crate's member is safe."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/rustimpact/workspace.go:145
    summary: A non-root member claims only its manifest directory, so a target source it keeps elsewhere (such as a `[lib] path` of `../shared/x.rs`) is owned by whichever member's directory holds the file, or by none, and the real owner and its dependents are missed when the file lies under another member.
    fix: "In internal/rustimpact/workspace.go parseMetadata, give every member, not only the root package, a claim for each target source file that lies outside its manifest directory (the file itself, as rootMemberClaims does for a file beside the root manifest). In internal/rustimpact/derive.go owner and DeriveChanges, let a claim that is the changed file itself add its member to reached in addition to the longest directory claim's member. Add a row to TestDeriveChanges for a member whose claim is a file under another member's directory."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gateslot/reinterpret.go:326
    summary: FlagRustCratesNarrowing reuses FlagDiffOnlyNarrowing's diff_only line, which tells a rust hub's operator the tier now runs over the tests the diff reaches, where the rust scoper selects crates.
    fix: "In internal/gateslot/reinterpret.go, move FlagDiffOnlyNarrowing's body after the scoper lookup into an unexported helper taking the reached-unit noun (\"tests\" or \"crates\") for the diff_only line; FlagDiffOnlyNarrowing passes \"tests\" and FlagRustCratesNarrowing passes \"crates\" instead of calling FlagDiffOnlyNarrowing. Update the second want line of the RiskPathsAndADiffOnlyTierAreFlagged row in TestFlagRustCratesNarrowing to \"over the crates\"."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: internal/rustimpact/derive_test.go:52
    summary: TestScope_Targets is a narrow test of one method that the broad TestDeriveChanges could hold as an assertion.
    fix: "In internal/rustimpact/derive_test.go, delete TestScope_Targets and add to TestDeriveChanges a `wantTargets []string` field, filled with literal words on the ALeafCrate_SelectsItAndEveryDependent row (`--package=app`, `--package=shapes`, `--package=tools`, `--package=units`) and nil elsewhere, asserted with slices.Equal against got.Targets() when non-nil. If F5 changes the words, use its form."
---

The diff makes the change the board entry asks for.
It adds the `rust-crates` scope kind and names it in the `rust` row.
`internal/rustimpact` reads `cargo metadata --no-deps` and narrows to the owning members and their transitive dependents.
The preset's tier0 takes `{targets}` with `--workspace` as its `all_targets`, and `docs/rust-hub.md` is rewritten.
No change falls outside the entry, and glyph scoping stays untouched.
The verdict is BLOCKING on one doc rule; the real defects are in the derivation's edges and the reinterpretation's operator lines.

Focus coverage:

- Workspace shapes: a virtual root, root-package claims, nested members, renames and removed members all derive correctly or fall back whole. A removed member or a root manifest change runs whole. A tier `dir` that is a subdirectory works. A second workspace runs whole on a change in the other one, as the import-closure kinds do for a path outside their dir. Targets outside the manifest directory are F7, the `target` drop is F2 and `[patch]` edges are F6.
- Build-configuration files: a root `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `.cargo/` or `.config/nextest.toml` runs whole, as the docs say. The same names inside a member narrow to that member, which cargo run at the root does not read anyway.
- Narrowed command: crates holding no test, or a `{args}` filter that matches none, end in nextest's exit 4, which the gate judges as 0. A name that is ambiguous with a dependency fails the tier red (F5).
- gatecli: `rustscope.go` mirrors `importscope.go` share for share. Card scope, base groups, the empty share, `diff_only` and low-risk `finalize` all go through the shared code. The `--guards` claim in `gatecli/doc.go` matches `tiers.go`.
- gatecli coverage: the registry test covers the entry. `rustShare` has no test of its own, but neither does its twin `importShare`. A gatecli test of the rendered words would only restate `Scope.Targets`, so this is not raised.
- Reinterpretation: F3 and F8. No hub gets the reused risk lines twice, because the diff-only reinterpretation shipped before the rust row and its marker is already set on every rust hub.
- Docs: F1 and F4. The rest of the docs and the commit messages match the code.

Neither the tier1 cargo integration test nor any `cargo` command could run here, since cargo is not on this machine.
The parse of `cargo metadata` output was judged against its documented format-version 1 fields only.

### [BLOCKING] Config keys named in short form in docs/rust-hub.md

**Location:** docs/rust-hub.md:30
**Issue:** PATTERN-config-key-names requires a config key named in a doc to be written in full.
Line 30 writes "its `all_targets`" and line 40 writes "the `finalize` key", where the full names are `gate.tiers.<tier>.all_targets` and `gate.gates.finalize`.

### [MEDIUM] A Rust module directory named `target` is dropped as tool output

**Location:** internal/rustimpact/derive.go:153
**Issue:** `keptPaths` splits a path's directory and drops the path when any segment is a row tool path.
`src/target/mod.rs` is therefore discarded. Alone it gives the empty scope, so the tier runs nothing and the gate passes untested code.
Cargo's build directory sits only at the workspace root.

### [MEDIUM] The way forward for a narrowed tier shrinks it instead of running it whole

**Location:** internal/gateslot/reinterpret.go:343
**Issue:** "Drop its targets placeholder" turns the preset command into `cargo nextest run --locked {args}`.
At a root that holds a package, cargo selects only that package or the default members, not the workspace.

### [MEDIUM] The gate config template still says the rust scoper runs whole

**Location:** internal/gateslot/template.yaml:56
**Issue:** Line 56 says "rust and none run every tier whole", and line 19 says a `diff_only` call "runs it whole under the none or rust scoper".
Both now contradict `rust-crates`, and operators read this template as the gate config's text.

### [MEDIUM] An ambiguous `--package=<name>` fails a narrowed tier

**Location:** internal/rustimpact/derive.go:32
**Issue:** When a member shares its name with another package of the resolved graph, cargo refuses the spec as ambiguous.
The gate forgives only exit 4, so the tier fails a correct change that the whole run passes.
The change description lists this bound, but `docs/rust-hub.md` does not.

### [LOW] `[patch]`-redirected dependencies give no member edge

**Location:** internal/rustimpact/workspace.go:130
**Issue:** A dependency with no `path` is skipped.
A registry requirement patched onto a member's path appears without a path in `--no-deps` output, so its dependents are never selected.

### [LOW] Target sources outside a member's directory go to the wrong owner

**Location:** internal/rustimpact/workspace.go:145
**Issue:** Only the root package claims its target sources.
Any other member claims its manifest directory alone, so a target file elsewhere is owned by another member or by none.

### [LOW] The reused diff_only line says "tests" for a crate scoper

**Location:** internal/gateslot/reinterpret.go:326
**Issue:** The line `FlagDiffOnlyNarrowing` builds names the tests the diff reaches.
Under the rust scoper, the narrowing selects crates.

### [LOW] TestScope_Targets is a narrow test the broad derivation test could hold

**Location:** internal/rustimpact/derive_test.go:52
**Issue:** It pins one method's output in a test of its own.
A `wantTargets` column on `TestDeriveChanges` would hold the same assertion.

## Rejected

- The code-correctness fork's note that an `EvalSymlinks` failure is labelled "cargo metadata failed": the fork itself rejected it. The whole fallback still names a cause the operator can act on.
