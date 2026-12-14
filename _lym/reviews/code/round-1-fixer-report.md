---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The entry switch is on header.Typeflag, not a default case on the FileInfo switch: Go's headerFileInfo.Mode (archive/tar/common.go) sets no type bit for TypeLink, so a hard link reads as a regular file there and would be written as an empty file instead of refused."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- F1: a run's directory source links only the crates its lease names (`20971db76`).
  `callerRun` keeps the lease's dependencies, and the session hands them to the runner in a farm-internal `runnerRequest` around the run request.
  The farm wire is unchanged.
  `runRequest` filters them by language for each `prepareRun`.
  `farmserve/doc.go`, `docs/gate-farm.md`, `docs/languages.md` and the change description say the same.
  Red check: with `tokio` added to the linked dependencies, `TestCargoLockPrepareRun/AHeldCrateTheRunDoesNotNameIsLeftOut` failed, holding `serde-1.0.0` and `tokio-1.0.0`.
  Not covered by a test: the carrying of the dependencies from the connection through the session to the runner.
- F2: `fetchCrate` fetches the archive into the call's own staging directory, and `crateArchivesDirName` is gone (`3c37ba288`).
- F3: an entry that is no directory or regular file fails the unpack, and a repeated file takes its last copy (`3c37ba288`).
  Red check: with the refusal replaced by a skip, `ASymbolicLinkEntryIsRefused` and `AHardLinkEntryIsRefused` failed with a nil error.
  With `O_TRUNC` removed, `TestCargoLockArchiveSendsTheUnpackedCrateAndReusesIt` failed on the leftover tail of the longer first copy.
- F4: the `CallerToolchain`, `writeToolchainRoot` and `DependencySource.Archive` docs name rustup and cargo-lock (`eaf4615c5`).
- F5: the `itemModuleDir` and `lastUse` comments in `trim.go` cover Rust crates and marking on use (`7c4e1f895`).

## Self-check

- fix-code-consistency, LOW: `farmserve/doc.go`'s trim description omitted the crate directory and its marking on use: fixed (`5662d99d3`).
- fix-code-consistency, LOW: the `LeaseRequest.Dependencies` doc and `farmserve/doc.go`'s lacking-dependency list omitted crates: fixed (`5662d99d3`).
- fix-code-consistency, LOW: the `ALooseFileIsLeftOut` row covered nothing of its own: fixed by removing it (`7c1353d96`).
- fix-code-correctness: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
