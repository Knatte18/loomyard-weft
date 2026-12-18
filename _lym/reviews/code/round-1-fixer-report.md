---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The remap moved into CardTargetDirs, but it takes a file check function, not a worktree string. cardFootprint and loadCard reach the disk only through SizeSource and hold no root, so SizeSource gained IsFile. An empty worktree string would also not keep the spelling-only mapping, since filepath.Join(\"\", dir) stats relative to the process directory. A member glyph or handle is not remapped, since it names a package and never a file."
---

## Changes

- F1 (fixed differently), commits `dcf52a4f1` and `3203769b8`:
  - `CardTargetDirs` maps an extensionless file target to its parent and marks it as naming no Go; `CardPackages`, `createdDirs`, the batch footprint and the batch estimate take that directory.
  - `SizeSource` gained `IsFile`, implemented by `diskSizes`, `treeSizes` in `tools/tokencount` and the test fakes.
  - `rebaselineDeps` in `internal/websterengine/rebaseline_test.go` now sets `Sizes`, since taking the `IsFile` method value from a nil source panics. Every production caller I read passes one.
  - `_lym/landing/summary.md` describes the new placement of the check, and its blast radius is now `loom`. `lym loom validate-description` passes.
- Tests, each red-checked at tier 0 with its code broken and then restored:
  - `TestCardTargetDirs/extensionless_file_on_disk_maps_to_its_parent_and_names_no_Go`: failed with the remap disabled.
  - `TestPeakContext/an_extensionless_file_target_counts_its_parent_directory`: failed with the remap disabled (29, want 37).
  - `TestDiskSizes`, the `IsFile` rows: failed with `diskSizes.IsFile` returning false.
  - `TestCardTargetDirs/member_of_a_package_replacing_a_file_keeps_the_package_directory`: failed with the member exclusion removed.
- `treeSizes.IsFile` has no test of its own.
- Gate: the last `lym gate test --guards` over `internal/planparser`, `internal/batcher` and `tools/tokencount` passed. `internal/websterengine` passed in the run before the first commit and was not changed after it.

## Self-check

- fix-code-correctness, MEDIUM, `treeSizes.IsFile` answers false for an executable file: fixed as proposed.
- fix-proposal, LOW, a member ref of a package replacing an extensionless file is remapped and `verify-package-missing` refuses it: fixed as proposed.
- fix-code-consistency, LOW, `diskSizes` type comment stale: fixed as proposed.
- fix-code-consistency, LOW, `TestDiskSizes` doc comment omits `IsFile`: fixed as proposed.
- fix-code-consistency, LOW, blast radius line names `planparser` alone: fixed differently, as `loom`, because the line takes one word.

## Disputed

## Deferred

## Handed to the parent

## Rulings
