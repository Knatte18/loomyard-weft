---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Two differences from the proposal. The upper bound never falls below the least size, since that is what a machine mounts with no size set and a refusal naming a smaller largest size could not be followed. The self-check showed the WSL farm-user exception still allowed a root larger than memory, so step 3 of the Windows script now fails at a set size above both the least size and WSL's MemTotal."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The 256 MB tolerance holds only while no size is set. Applied to a set size, as proposed, it would ignore an operator's change of 256 MB or less and leave the root unchanged."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## What changed

- F1: step 1 of the Windows script raises WSL's memory to the host's memory less `windowsReserveMB` (8192 MB, my choice), and never under the farm's need.
  The need is the `{wslgb}` floor, so the `{wslmb}` placeholder is gone.
  `docs/gate-farm.md`, the `ram-root` Long text, the step 1 rem lines and `peerengine/doc.go` say so.
- F2: step 3 reads `netdirs.MemInfoFile` through a `{meminfo}` placeholder.
- F3: step 1 replaces a memory line only when it read it, names an unread value and leaves it, and counts a missing key as half the host's memory.
- F4 (fixed differently): `runRAMRoot` refuses a set size above the memory less the slots' and the machine's own, except on a WSL machine outside own-user mode.
  Step 3 of the Windows script refuses a set size above WSL's memory.
- F5: the change description is `one-way` with blast radius `machine`, names the `.wslconfig` rewrite, and describes the changes of this round.
  `lym loom validate-description` passes.
- F6: step 9 fails on a size that is not a number, before it writes the record.
- F7 (fixed differently): `ramRootSizeReason` ignores a difference within `ramRootSizeToleranceMB` for a size that follows memory, and compares a set size exactly.
- F8: the peer doc line lists `ram-root`.
- F9: `TestFarmStatusOfARecord` asserts `ram_root` on a row with a root and its absence on a row without one.
  The row field is `tt.record`, as the finding guessed.
- F11: a successful remount clears `unfitWarned`.
- F12: the `fakeRoot` doc names the size.
- F13: the three named doc comments, and three more of the same kind in `peerengine`, state behavior without naming other symbols.

`lym gate test --guards` passed over the changed packages before each commit.

Red checks, all on tier0, each failing with its code broken and restored afterwards:

- `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`: failed with the `{meminfo}` replacement, the step 9 `case` guard and the host-based `$gb` removed,
  and in a second run with the step 3 memory bound removed.
- `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`: `ASizeWithinTheTolerance` failed with exact comparison,
  and `ASizeSetWithinTheTolerance` failed with the tolerance applied to a set size.
- `TestFarmStatusOfARecord`: failed with `ram_root` never set.

Not checked by a test:

- The new PowerShell and shell of the Windows script are checked by text assertions only; neither ran on Windows or WSL.
- The upper bound in `runRAMRoot` has no test, since the verb has no CLI test.

## Self-check

- fix-code-consistency, LOW, doc comments still naming other symbols: fixed.
- fix-code-consistency, LOW, `ram-root` texts silent on the tolerance: fixed.
- fix-code-correctness, LOW, the tolerance swallows a set size: fixed.
- fix-code-correctness, LOW, the missing-key default of step 1 never changes the outcome with the current constants: disputed, every fix worse.
- fix-proposal, MEDIUM, the tolerance swallows a set size: fixed, merged with the correctness finding.
- fix-proposal, MEDIUM, the WSL exception allows a root larger than memory: fixed differently, in step 3 rather than step 1, since step 3 mounts the root whatever step 1 did.

## Disputed

- Self-check, missing-key default (`lymnet/peerengine/windowssetup.go:101`), ground `every fix worse`.
  The premise holds: the target is at least 22 GB and at least about 9 GB under the host's memory (`lymnet/peerengine/ramroot.go:16`, `lymnet/peerengine/ramroot.go:22`), so it always passes half the host's.
  Removing the comparison would let step 1 lower WSL's memory once a larger reserve constant puts the target under half the host's, which is the defect F3 reported.

No review finding is disputed.

## Deferred

Nothing deferred.

## Handed to the parent

Nothing handed over.

## Rulings

No parent ruling reached this round.
