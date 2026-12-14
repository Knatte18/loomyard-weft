---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/sourceformat/step.go:75
    summary: rustfmt run on a changed .rs file also rewrites the out-of-line child modules it declares (mod x;), which Format never measures, so the step commits only the requested files and leaves the child rewrites uncommitted in the worktree, unrestored by putBack
    fix: "In Step.Run (internal/sourceformat/step.go), right after the Format call, read verifytree.DirtyPaths(s.Root) again. The step ran only on a clean worktree, so every dirty path that is not in outcome.Rewritten is a file a formatting program rewrote unasked. Write each such path back to its HEAD bytes, read with repo.FileAt(\"HEAD\", path) from internal/gitrepo/treereads.go, and add one note per path naming the language's program and the file it rewrote without being asked. Do this before the len(outcome.Rewritten) == 0 return, so the worktree is clean whatever happens next. The alternative is to commit those paths with the rewrite, but that widens the branch's diff to files the branch never changed, so restoring is the recommended choice. rustfmt's own way to leave child modules alone, skip_children, is an unstable option that stable rustfmt refuses, so it is no fix. Add a row to docs/rust-hub.md's Formatting section: rustfmt also formats the files a changed file declares as modules, and the step puts those back. Cover it with one Step test whose formatter rewrites a file outside the request, such as a tool entry swapped into the formatters map from a package-internal test, asserting that the worktree is clean after Run. Unverified: whether such a swap fits the package's existing Step tests, which were not read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sourceformat/rustfmt.go#manifestEdition
    summary: the edition comes from the first edition line of the root Cargo.toml for every file, so a virtual workspace whose members set their own edition gets no --edition and is parsed as 2015, and a member whose edition differs from the root's is formatted under the wrong edition and style edition
    fix: "Resolve the edition per file: for each file, walk up from its directory to the nearest Cargo.toml and read that manifest's package edition. Where it says edition.workspace = true, read [workspace.package] edition from the root manifest. Group the files by edition and run rustfmt once per group with that group's --edition, and a group with no edition gets no --edition. The tool hook returns one argument list per call today (formatter.tool in format.go), so either let rustfmt's entry return its groups, or give the rustfmt kind a hook that splits group.files before runTool. Extend TestManifestEdition's rows to a virtual workspace with a member edition and a member whose edition differs from the root's. Update the Formatting section of docs/rust-hub.md and the rustfmt bullet in internal/sourceformat/doc.go to say that the edition is per crate."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:16
    summary: "the gate config template still enumerates only the old kinds and rows: line 16 lists counters as go-json, vstest, pytest or vitest; lines 21-22 give the results rule of pytest and vitest but none for nextest; line 55 lists the scoper rows as go, dotnet, python, typescript and none"
    fix: "In internal/gateslot/template.yaml, line 16: make the counter list (go-json, vstest, pytest, vitest or nextest). After line 22, add one comment line: a tier with counter nextest must set results: junit and hold {args} in its command; before each invocation the gate writes a tool config file beside its JUnit file and puts --tool-config-file=lym:<config> --profile=lym-gate at the front of {args}, then takes the run's counts and failed tests from that file; a call's own words after -- may then hold no --profile, -P or --tool-config-file option; such a tier stays on the calling machine. Line 55: list the rows as go, dotnet, python, typescript, rust and none, and say that rust, like none, runs every tier whole and leaves red-first unjudged."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: docs/rust-hub.md:116
    summary: the hub doc never says that cargo-nextest runs no doctests, so a Rust hub's doctests are run by no gate key and a broken doc example lands green, while the doc's opening line says the gate builds the workspace's tests and runs them
    fix: "In docs/rust-hub.md's Tiers section, beside the existing #[ignore] bound, add a bound: cargo-nextest runs no doctests, and the build step's cargo test --no-run compiles none, so no tier the preset writes runs a crate's doctests. A hub that relies on them runs cargo test --doc by hand or in CI. Narrow the opening sentence on line 3 of the file to say the gate runs the workspace's unit and integration tests."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmroute.go:208
    summary: the field comment of ResultsFileStaysLocal now says the farm cannot write or send the file back, but the printed cause for BarResultsFile still says the farm would keep the results file, which is wrong for a nextest tier, and the comments at internal/farmcore/placement.go:32 and :73 still give the old meaning
    fix: "In internal/gatecli/farmroute.go:208, change the cause to say that the tier asks for a results file no farm run can write or send back. Reword the BarResultsFile comment at internal/farmcore/placement.go:32 and the RunFacts.ResultsFileStaysLocal comment at :73 the same way, to match the field comment in internal/langtable/counters.go. Unverified: whether a test asserts the old cause text. Grep internal/gatecli's tests for \"which the farm would keep\" and update any match."
---

### [BLOCKING] The rustfmt step leaves unasked child-module rewrites in the worktree

**Location:** `internal/sourceformat/step.go:75`, with `internal/sourceformat/rustfmt.go#rustfmtTool` and `internal/sourceformat/format.go:135-144`

**Issue:** stable rustfmt, given `src/lib.rs`, also formats every out-of-line module that file declares, such as `mod parser;` → `src/parser.rs`, whether or not the branch changed it.
`Format` reads `before` and computes `Rewritten` over the request's files alone, so `Step.Run` stages and commits only those.
The child module's rewrite stays as an uncommitted change in the run's worktree, and `putBack` never restores it.
That breaks the step's contract that it leaves the worktree as it found it (`step.go:50`, and the package doc's "A rewrite it cannot commit is put back").
Each later format step then sees a dirty tree and formats nothing (`step.go:57-60`).
The verify gate also runs over a tree that is not the commit the formatted-trees record names.
`docs/rust-hub.md`'s Formatting section says the step commits the rewrite of the changed files, and is silent on this.
This was reasoned from rustfmt's documented behaviour, which is to format child modules unless the unstable `skip_children` is set.
No rustfmt is on this machine, so it was not run.

### [MEDIUM] One root-manifest edition for every crate of a workspace

**Location:** `internal/sourceformat/rustfmt.go#manifestEdition`

**Issue:** `rustfmtTool` reads only `<root>/Cargo.toml` and takes its first `edition = "…"` line.
A virtual workspace whose members each set `edition = "2021"`, with no `[workspace.package]` edition, gets no `--edition`.
rustfmt then parses as 2015, fails on 2018+ syntax such as `async fn`, and exits non-zero, so that hub's Rust files are never formatted.
A root package at 2024 with a member at 2021 formats the member under the 2024 edition and style edition, unlike `cargo fmt`, so the step commits churn.
The hub doc names "a Cargo workspace or package" as the supported setup, so both layouts are in scope.

### [MEDIUM] The gate config template misses the nextest counter and the rust row

**Location:** `internal/gateslot/template.yaml:16`, `:21-22` and `:55`

**Issue:** the template is where an operator reads which counters and scoper rows exist and what each results rule owns.
It still lists the four older counters, gives no results rule for nextest, and lists the scoper rows without `rust`.
The three sites are filed as one enumeration gap.

### [MEDIUM] The hub doc does not say that doctests never run

**Location:** `docs/rust-hub.md:116`

**Issue:** cargo-nextest does not run doctests, and the preset's build step, `cargo test --no-run`, runs nothing.
No tier the preset writes ever runs a crate's doctests.
The doc states the `#[ignore]` bound but not this one, and its opening line says the gate builds and runs the workspace's tests.
An operator moving from `cargo test` loses doctest coverage without being told.
The focus directive asked for this question to be settled.

### [LOW] The farm bar's cause still gives the old meaning of ResultsFileStaysLocal

**Location:** `internal/gatecli/farmroute.go:208`

**Issue:** the diff widened `ResultsFileStaysLocal` to cover a file the farm cannot write, which is the nextest case.
The printed cause "asks for a results file, which the farm would keep" and the two `farmcore` comments were left with the old meaning.
On a hub with a farm language and a nextest tier, the line misstates why the run stays on this machine.

## Rejected

- code-correctness F3 (the prepare error reaches only the log, and the run message names a missing JUnit file): this matches the existing, documented handling of a results directory that cannot be made (`startInvocationResults`'s doc comment), and the tier still fails loudly. It is a convention the diff follows, not a defect it adds.
- Naming `lang-rust-row` in the research index and preamble: the index's existing outcomes cite landings by task slug, such as `research-index-outcomes` and `dotnet-workload-notify-off`, so this follows the repository's own convention.
- The nextest owned-words check: `--profile`, `--profile=`, `-P`, `-P<name>`, `--tool-config-file` and `--tool-config-file=` are all caught. A bare `--` and filtersets pass. clap refuses a second `--profile` from a tier command. `NEXTEST_PROFILE` loses to the command-line word. Nothing was found to fix.
- The exit codes 4, 94, 96, 100, 101 and 104 match cargo-nextest's published exit codes as far as could be checked without the program. No finding.
- Every farm path keeps a nextest tier local: `BarResultsFile` precedes the `FarmAsked` check in `RunBar`, and the farm words path that skips `prepareResults` is unreachable for this kind. No finding.

## Focus departures

- "Tests: settle whether TestNextestJUnitContract exercises the words as a gate run builds them and pins the claims the comments rest on (absolute junit.path, exit 4 with an empty run), whether it ran or skipped here …": settled in part, without a run. The test uses the gate's own `writeNextestToolConfig` and `nextestResultsWords` and an absolute JUnit path, so it pins the absolute `junit.path` claim when cargo-nextest is present. It does not run an empty selection, so the exit-4 claim stays unpinned. Per the rubric that is no finding, since an empty run fails loudly rather than landing wrong code. `cargo`, `cargo-nextest` and `rustfmt` are absent on this machine, so the test skips here and no tool behaviour could be driven live. The rubric directs a gate test run to the main session, and none was made in this review.
