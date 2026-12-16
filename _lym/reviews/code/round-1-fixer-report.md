---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "copyTree leaves the top-level .git out of every copy it makes, so layOut and keepBuiltTree are both covered by one rule and layOutTree needs no os.RemoveAll of its own. Not made: the os.RemoveAll in layOutTree, which would repeat that rule. The unverified point: InitEmpty makes the repository anew and a tree that arrives as a tar holds no .git, since its unpack refuses one, so a run of a kept build needs nothing of the earlier one."
  - id: F2
    disposition: fixed-differently
    reason: "Made as proposed but for the walk. copyDir reads each directory through root.OpenFile and ReadDir instead of walking root.FS(), whose paths io/fs requires to be valid UTF-8, so a tree with another name would no longer copy. Added: buildStore.keep drops an entry that is no directory after its rename, since a live run could swap a link in between keepBuild's Lstat and the rename, and markUsed would follow it."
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
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

## What changed

- F1, F2: `copyTree` reads its source through an `os.Root`, refuses a source that is no directory,
  copies only what the opened handle says is a regular file, and leaves out the top-level `.git`.
  `runDir.empty` removes and remakes the directory under an identity of the run's own.
  `openNonBlock` is new in the two `nofollow_*.go` files.
- F3: `EnterOwnUser` waits on the children an earlier image left.
- F4: `MountOwnUser` mounts the RAM root without reading the mount table.
- F5: `installRelease` records a release the machine already holds; `storeRunningRelease` lost the unreachable error.
- F6: `peers` leaves out a peer with no identity; `makePeer` remakes an empty directory the server's own user holds.
- F7: the guide places each peer's caches under that peer's directory.
- F8, F10: the Hello names the farm machine for its own key; a caller refused for its key is closed after the retry span.
- F9: `refusedHere` appends a way forward to each cause that holds none.
- F11: own-user forms for the tool floor, lacking packages and missing RAM root messages.
  The scheduler's no-root and busy refusals are of the same set and got one too.
- F12: comments of the language seam and the `lymdirs` package doc, with the sibling comments of the same wording.
- F13, F14: as proposed.

## Red checks

Each was run with the covered code broken, failed, and was restored.

- `TestBuildStoreKeepsALaterRunsTree`: without the `.git` skip the kept and laid-out trees held `.git`;
  without the check in `keep`, the time of the directory the link named changed.
- `TestEmptyingARunOfAnotherIdentityMakesItsDirectoryAnew`: the emptied directory was the one the earlier handle named.
- `TestOnePeerWithNoIdentityLeavesTheOthersListed`: `peers()` returned the identity error and no peer.
- `TestFarmReleaseRecords/AnOwnUserFarmKeepsToTheKeyItsMachineTrusts`: the refused caller's connection was never closed.
- `TestOwnUserFarmInstallsAReleaseAsItsMachineDoes/AReleaseWhoseLymTheMachineHoldsAlready`: release 0 ran, not 30.

No test covers F3, F4, the texts of F9 and F11, or the empty-directory removal in `makePeer`.
The swap of a file or directory for a link during a copy (F2) is not driven.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the busy refusal still pointed both kinds of server at cache directories "in the RAM root":
  fixed, merged with the same remark fix-proposal made outside its lens.
- fix-proposal: no findings of its own lens.

## Disputed

None.

## Deferred

None.

## Rulings

None.
