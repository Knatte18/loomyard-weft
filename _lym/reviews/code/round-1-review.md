---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/rust.go#prepareRun
    summary: Each Rust run's directory source links every crate the farm holds, not only the crates of the run's Cargo.lock, so one held crate whose manifest the run's cargo cannot load fails every Rust run on that farm.
    fix: "In internal/farmserve/rust.go, link only the crates the run names into the run's directory source. Steps: (1) In internal/farmserve/language.go, give runPreparer.prepareRun and language.prepareRun a third parameter, the run's dependencies of that language ([]farmwire.Dependency). Change npmLockDependencies.prepareRun in internal/farmserve/node.go to the new signature and have it ignore the parameter. (2) In cargoLockDependencies.prepareRun, stop reading the whole cache with os.ReadDir. For each named dependency, take farmwire.CrateDir(dep), skip it when that returns false or when the crate's farmwire.CrateChecksumName file in cache is not a regular file, and link that one directory as now. (3) Carry the dependencies to the runner. The farm learns them as farmwire.LeaseRequest.Dependencies at internal/farmserve/connection.go:351, but runRequest in internal/farmserve/runner.go:164-170 only sees farmwire.RunRequest and RunnerOptions. Unverified: how the run session hands the lease's request to the runner process. connection.go was read only around line 351 and runsession.go only at 200-230, so the fixer picks the carrier, such as a field of RunnerOptions or of the request the session hands the runner, filtered with Dependency.LanguageIn to each prepared language. (4) In internal/farmserve/rust_test.go TestCargoLockPrepareRun, add a row where the cache holds a whole crate the run does not name and that crate is not linked. Unverified: that the row fails against the current code. It should, since the current loop links every marked directory."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/cargolock.go#fetchCrate
    summary: Two gate calls fetching the same crate share the archive path archives/<name>-<version>.crate, so one call's deferred os.Remove can delete the archive the other just renamed into place, and the other call's unpack then fails with ENOENT.
    fix: "In internal/farmlisten/cargolock.go fetchCrate, create the staging directory (os.MkdirTemp(dir, \"unpack-\")) before the fetch. Fetch the archive into filepath.Join(staging, crateDir+\".crate\"), unpack from there, and drop the deferred os.Remove of the archive; the deferred os.RemoveAll(staging) already removes it. Remove the crateArchivesDirName constant, which nothing else uses."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/cargolock.go#unpackCrate
    summary: unpackCrate silently drops symlink, hard-link and other non-regular tar entries. The written .cargo-checksum.json has an empty files map, so cargo cannot notice the missing file, and the farm builds a crate that differs from what crates.io serves. A tar that repeats an entry also fails on O_EXCL in writeCrateFile.
    fix: "In internal/farmlisten/cargolock.go unpackCrate, add a default case to the switch on the entry's type. It returns fmt.Errorf(\"the entry %q is no directory or regular file\", header.Name), so the fetch fails and names the entry, as the outside-the-directory refusal does. In writeCrateFile, open with os.O_WRONLY|os.O_CREATE|os.O_TRUNC in place of O_EXCL, so a repeated entry takes the last copy, as a tar extraction does. Optionally add a row with a symlink entry to TestCargoLockArchiveRefusals in internal/farmlisten/cargolock_test.go."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmlisten/provision.go#CallerToolchain
    summary: The doc comments that list each farm kind's behaviour leave out the new kinds. CallerToolchain (provision.go:57-71) and writeToolchainRoot (provision.go:188-194) omit rustup, and DependencySource.Archive (dependencies.go:376-386) omits cargo-lock.
    fix: "Add one or two lines on rustup to the CallerToolchain doc in internal/farmlisten/provision.go. The rustup toolchain is the sysroot `rustc --print sysroot` prints in dir, resolved. Its version is rustc's release, a pre-release's commit date after it, `+nextest` and cargo-nextest's version. A sysroot of /usr or /usr/local, or one not laid out as rustup's, fails the read. Add one line to the writeToolchainRoot doc in the same file. A rustup toolchain travels without share and lib/rustlib/src, with the cargo-nextest on this machine's PATH in its bin directory. Add two lines on cargo-lock to the DependencySource.Archive doc in internal/farmlisten/dependencies.go. A crate travels unpacked, every file of its directory, as a cargo directory source keeps it. A crate the cargo-lock kind's directory lacks is fetched from crates.io's download URL, checked against the lock's SHA-256 and unpacked there."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/trim.go:31
    summary: The itemModuleDir comment still names only a Go module or a NuGet package version, and the cacheItem.lastUse comment at trim.go:56 says an extracted dependency is marked when extracted. cargo-lock crate directories are now itemModuleDir items, and their use is marked by markUsed.
    fix: "In internal/farmserve/trim.go, change the itemModuleDir comment at line 31 to read: a dependency a cache holds extracted, such as a Go module, a NuGet package version or a Rust crate. Change the lastUse comment at line 56 to read: an extracted dependency is marked when extracted, and a dependency kind that records each use marks it on use."
---

Every change traces to the Goal's Build list in the decision record: the rust farm block, the rustup and cargo-lock kinds on both ends, nextest on the farm, and the docs.
The code-scope lens found no unrequested or missing scope.
One defect blocks: the farm's per-run directory source.

### [BLOCKING] The run's directory source links every crate the farm holds

**Location:** `internal/farmserve/rust.go#prepareRun`

**Issue:** `prepareRun` reads the whole `deps/cargo-lock` cache and links every crate directory that holds its checksum file into the run's directory source.
`runPreparer.prepareRun` gets only `temp` and `cache` (`internal/farmserve/language.go:148-154`, `:266-270`), so it cannot narrow the set to the run's lock.
cargo's directory source loads the manifest of each subdirectory that holds a `Cargo.toml`, and one that fails to load fails the whole source.
That behaviour is recalled from cargo's `DirectorySource`; no cargo was run here.
The farm's crate cache is shared by every hub and toolchain the farm serves.
A crate one hub keeps, such as an `edition = "2024"` crate, then fails the build of another hub's run on a cargo older than 1.85.
The tier goes red on code it never judged.
Every cargo invocation also walks every held crate's files, so its start time grows with the cache.

### [LOW] Concurrent fetches of one crate share an archive path

**Location:** `internal/farmlisten/cargolock.go#fetchCrate`

**Issue:** `archivePath` is `archives/<name>-<version>.crate` under the hub's fetch root, which every worktree's gate calls share.
`fetchFile` renames each call's download onto that one path, and each call removes it after unpacking.
Call A's removal can land after call B's rename and before B opens the archive, so B's unpack fails with ENOENT and its farm attempt is lost.

### [LOW] unpackCrate drops link entries without a word

**Location:** `internal/farmlisten/cargolock.go#unpackCrate`

**Issue:** The switch handles only directories and regular files, so any other entry is skipped.
The written `.cargo-checksum.json` holds an empty `files` map, so cargo checks no file and cannot catch a crate that lost one.
`writeCrateFile` opens with `O_EXCL`, so a tar that repeats an entry fails the fetch.

### [LOW] Kind listings in farmlisten doc comments omit rustup and cargo-lock

**Location:** `internal/farmlisten/provision.go#CallerToolchain`

**Issue:** `CallerToolchain` and `writeToolchainRoot` in `provision.go`, and `DependencySource.Archive` in `dependencies.go`, each list every kind's behaviour.
After this change none of them names the kinds it added.
`farmlisten/doc.go` was updated; these symbol docs were not.

### [NIT] trim.go comments name only Go modules and NuGet packages

**Location:** `internal/farmserve/trim.go:31`

**Issue:** cargo-lock crate directories are now `itemModuleDir` items whose use `markUsed` records.
The `itemModuleDir` and `lastUse` comments describe only the older kinds.

## Rejected

- The protocol bump with a `two-way` door: the rubric's door rule names record and board formats, and the farm protocol's version hold keeps a mismatched pair apart until both update.
- The nextest farm words and config: the shell word `--tool-config-file=lym:"$LYM_RESULTS_CONFIG_FILE"` expands to one argument, the farm's path is absolute, and the TOML literal holds a path the farm builds itself.
- A crates.io version holding `+`, such as `wasi 0.11.0+wasi-snapshot-preview1`: static.crates.io answered 200 for both the raw and the %2B form.
- Removed assertions in `langtable_test.go`: the Python version cases moved into the new table unchanged, and the dropped `rust.Farm == nil` check gave way to the rust farm block's positive facts.

## Focus departures

- Directive: "No real cargo, cargo-nextest or rustfmt has run for this change: check each assumption about their behaviour against their documented contracts, ..."
  Neither cargo nor cargo-nextest is installed on this machine, and the round read none of their documentation.
  The only checks against the real substrate were the crates.io download URL, probed over HTTPS, and the `--tool-config-file` shell word, checked by reading.
  The empty `files` map, the directory source made of links, the crates.io replacement through `CARGO_HOME`, `CARGO_NET_OFFLINE` and the version output forms rest on recall of those tools' behaviour, and F1 rests on it too.
  A real Rust farm run is still needed to settle them, as the change description's own list says.
