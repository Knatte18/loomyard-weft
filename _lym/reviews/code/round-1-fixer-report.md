---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The wrapped AnchorGateError already names its way forward, the anchored directory (internal/lymcwd/anchor.go:118-124), which need not be a worktree root. So the proposed \"run it from the root of a worktree\" would be wrong in a hub anchored at a subpath. The gate refusal now passes through with no appended text, and other resolve errors keep the old way forward."
  - id: F10
    disposition: fixed
---

## Changes

- F1: `TestArea/APaneWritesOnlyTheGrantedDirectories` expects the file write in the creel directory to succeed, and its comment says so.
  The commit carries a `Loosened-Check` line.
- F3: `hostInputs` lists the grant list file.
- F4: the `lym beam start` help and the `beamcli` package doc no longer say the start refuses.
- F5: the change description's door is `one-way`; `lym loom validate-description` passes.
- F6: the three passages name the grant list write as the exception.
- F7: `TestAreaCLI` pins that a refused grant write leaves the grant list file as it was.
- F8: the show subtest is gone, and its assertions on `path_grants` and `contract` sit in the grant list subtest.
- F9: fixed differently, as above. The resolve and its refusal are now `hubOfWorktree`.
- F10: `grantsFileWayForward` is built from `ConfigModule` and `GrantsKey`.

Gate: `lym gate test --tier 2` over `areacli`, `areaengine` and `beamcli` passed after the last code change.
`TestArea` ran on this kernel (7.3) and passed.

Red checks, one `--tier 2` run of `-run TestArea` on `areacli` with three breaks, all restored before anything else was committed:

- `TestArea/APaneWritesOnlyTheGrantedDirectories`: with the creel rule narrowed to read, the file write answered `EACCES` (`area_test.go:871`), as did the bind.
- `TestAreaCLI/TheGrantListIsSetFromAHostShellOutsideTheHub`, F8: with `contract` renamed in `show.go`, it failed at `cli_test.go:288`.
- The same subtest, F7: with the grant list written ahead of `ParseGrants`, it failed at `cli_test.go:301`.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW, "the file" in `docs/overview.md` reads as the grant list: fixed.
- fix-consistency, LOW, `lym area init` still appends the second way forward after the anchor gate's: fixed, through `hubOfWorktree`.
- fix-affected-set, LOW, the switch refusal text says a host shell sets the switch alone: fixed.
- fix-affected-set, note on `init.go`: the same defect as the second fix-consistency finding.

## Disputed

## Deferred

## Rulings
