```yaml
lens: code-correctness
outcome: reported
```

## Lens: code-correctness

### What I ran through each function

- `cargolock.go` `readLockedCrates`:
  - A lock with no packages gives `nil, nil`. Correct.
  - A lock holding serde 1.0.0 under both the git and the sparse source is deduped and sorted. Correct.
  - A git source, another registry, a missing checksum and a parse error each give their cause. Correct.
  - `wasi 0.11.0+wasi-snapshot-preview1` passes `CrateDir`. Correct.
- `cargolock.go` `crateDownloadURL`: built for a `+` version, the URL answers 200 from static.crates.io both raw and as %2B (handler's probe). Correct.
- `cargolock.go` `archive`:
  - An empty fetch root gives an error. Correct.
  - A dependency the lock does not name gives an error. Correct.
  - A crate already unpacked is not fetched again, and its files travel with the marker last. Correct.
- `cargolock.go` `fetchCrate`:
  - A checksum mismatch leaves no file behind, since `writeWhole` removes its temp file. Correct.
  - An unpack error leaves no crate directory and removes the staging directory and the archive. Correct.
  - When the rename lands on a directory another call already placed, it is taken because its marker is there. Correct.
  - Two calls fetching the same crate at once: wrong (F2).
- `cargolock.go` `unpackCrate`:
  - An entry outside the crate's directory is refused. Correct.
  - The crate's own `.cargo-checksum.json` is skipped. Correct.
  - A file executable by its owner keeps its exec bit. Correct.
  - A symlink or hard-link entry is dropped silently, and a repeated entry fails on `O_EXCL`: wrong (F3).
- `cargolock.go` `crateFiles`: the marker is left out of the list. Correct.
- `rust.go` (farmlisten) `rustupVersion`:
  - Stable, nightly and beta outputs give the documented versions, and each matches the row's `version_pattern`. Correct.
  - `rustc 1.85.0-nightly` with no date gives an error. Correct.
  - Empty output gives an error. Correct.
- `rust.go` (farmlisten) `rustupRoot`:
  - A link to a toolchain is resolved. Correct.
  - `/usr` is refused. Correct.
  - A root lacking `lib/rustlib` is refused. Correct.
- `rust.go` (farmlisten) `keepsDistributionEntry`: `share`, `lib/rustlib/src` and everything below them are dropped, and `lib/rustlib/srcx` is kept. Correct.
- `rust.go` (farmlisten) `carriedFiles`:
  - With no `cargo-nextest` on PATH it gives an error. Correct.
  - A root that already holds `bin/cargo-nextest` sends its own copy, which `writeToolchainRoot` handles. Correct.
- `rust.go` (farmlisten) `callerToolchain`: the program order `[rustc, cargo, cargo-nextest]` fits indices 0 and 2. Correct.
- `farmwire` `CrateDir`, `crateHeldFiles`, `isCrateFile`, `isCrateMarker`:
  - Parent steps, a slash in the name and a bare crate directory are all refused. Correct.
  - A checksum file in a subdirectory is not taken as a marker. Correct.
- `farmserve` `writeResultsConfig`:
  - `""`, `junit.xml`, `.x` and `a/b` are each refused. Correct.
  - The placeholder is replaced, and the file lands beside the JUnit file. Correct.
  - The runner returns a refusal with a nil error, and an error with no refusal. Correct.
- `runner.go` results-config branch:
  - It runs only when the request names JUnit, and the run's own settings win over a sent `LYM_RESULTS_CONFIG_FILE`. Correct.
- `farmattempt.go` `farmRunRequest` with nextest: the words and config match the test, share words follow, and `ResultsConfig` stays nil for other kinds. Correct.
- `nextest.go`: the local path goes through `nextestConfigWords` and `nextestToolConfig` and keeps the same output. Correct.
- `farmserve/rust.go` `cacheItems`:
  - An absent cache gives no item. Correct.
  - Each crate directory is one item and a loose file is one item. Correct.
- `farmserve/rust.go` `markUsed`: `path.Dir` of the marker is the crate directory. Correct.
  - Trims run only once no run holds slots (`scheduler.go:131-140`), so a linked crate is not removed under a running run.
- `farmserve/rust.go` `prepareRun`:
  - An absent cache gives an empty source plus the config. Correct.
  - Partly received crates are skipped. Correct.
  - Every held crate is linked, whatever the run's lock: wrong (F1).
- `cargoSourceConfig`: a quote or a control character in the path gives an error. Correct.
- `langtable`: the kind indices line up with the name lists, and nextest's declaration drops `ResultsFileStaysLocal`, so `RunBar` lets it through. Correct.

### Findings

**F1 — BLOCKING, design**
- Location: `internal/farmserve/rust.go:156-185` (`cargoLockDependencies.prepareRun`).
- Summary: each run's directory source links every crate the farm holds, not just those in the run's own `Cargo.lock`.
- Why it breaks: cargo's directory source loads the manifest of every subdirectory that holds a `Cargo.toml`, and any one that fails to load fails the whole source. From memory of cargo's `DirectorySource::block_until_ready` (`src.load()?` / `root_package()?`); not checked, since no cargo is installed here.
- Trigger: a crate held for another hub or a newer toolchain, such as one with `edition = "2024"`, read by a run whose cargo is older than 1.85. Every Rust run on that farm then fails its build and the tier goes red on code it never judged.
- Side cost: every cargo invocation also walks every held crate's files, so cost grows with the shared cache.
- Evidence: the loop over `os.ReadDir(cache)` links each directory that has a marker (rust.go:168-178 of the diff). `runPreparer` gets only `temp` and `cache`, never the run's dependencies (`farmserve/language.go:266-270`, `:148-154`).
- Fix: link only the crates of the run's requested cargo-lock dependencies, through `CrateDir`, and pass the request's dependencies into `prepareRun`.

**F2 — LOW, design**
- Location: `internal/farmlisten/cargolock.go:209-220` (`fetchCrate`).
- Summary: two gate calls fetching the same crate share one archive path, `archives/&lt;name&gt;-&lt;version&gt;.crate`.
- Sequence: call A's deferred `os.Remove(archivePath)` can delete the archive call B just renamed into place. B's `unpackCrate` then fails on `os.Open` with ENOENT, so B's `Archive` fails and its farm attempt is lost.
- Evidence: `archivePath` is built from the crate alone (cargolock.go:211). `fetchFile` and `writeWhole` rename onto that shared target (dependencies.go:654-686).
- Fix: fetch into a per-call name, such as inside the `MkdirTemp` staging directory, before unpacking.

**F3 — LOW, design**
- Location: `internal/farmlisten/cargolock.go:247-294` (`unpackCrate`, `writeCrateFile`).
- Summary: a symlink or hard-link entry in a `.crate` is dropped without a word.
- Why it matters: the `.cargo-checksum.json` is written with an empty `files` map, so cargo cannot notice the missing file. The farm then builds a crate that differs from the one crates.io serves.
- Second case: a tar that repeats an entry fails on `O_EXCL`, where cargo's own extraction overwrites it.
- Evidence: the `switch` handles only `IsDir` and `IsRegular` (cargolock.go:283-292). `O_EXCL` is at cargolock.go:306.
- Fix: refuse an entry type it cannot unpack, with an error naming the crate so the tier stays local, or resolve link entries inside the crate.

### Tool calls
- `grep` of `fslink.CreateDirLink` and of the `.trim()` call sites: to see whether a link clobbers and when a trim can run against a live run's links; the manifest did not cover either.
- `sed` of `farmserve/scheduler.go:110-160`: to confirm a trim runs only once no run holds slots, which rules out a trim race for F1's links.

I created no throwaway repositories.
