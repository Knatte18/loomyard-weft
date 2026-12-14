---
verdict: APPROVED
findings:
  - id: F4
    carries: F4
    severity: MEDIUM
    class: consistency
    location: internal/fabricengine/destroy.go:1656
    summary: "The arbiter's ruling keeps the ungated host-git executors on condition that each doc comment states the guard it meets instead of the gate, and removeMergeState, writeDetachedHead and resetIndexAndWorktree do not"
    fix: "In internal/fabricengine/destroy.go rewrite three doc comment lines, one line for one line, because the file is exactly at its cmd/lym/filelength_test.go ratchet entry and may not gain a line. Replace the comment of removeMergeState with `// removeMergeState removes the merge state files of gitDir, which the host resolved, following no symlink below it.` Replace the comment of writeDetachedHead with `// writeDetachedHead writes sha as the detached HEAD of gitDir, which the host resolved, following no symlink below it.` In the comment of resetIndexAndWorktree replace the line `// confined is the handle on that worktree.` with `// Its guard is confined, that worktree's handle, whose git writes only what the host git policy grants.` Change no pattern file."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

# Code review, round 2

The round-1 fixes hold, and I found no new BLOCKING defect on their changed hunks.
The one open item is the part of the F4 ruling that the fixes did not carry out.

Evidence run on the branch:

- `go vet` over `fabricengine`, `fabriccli`, `fabriccore`, `webstercli`, `loomcli` and `creelcli` printed nothing.
- `lym gate test ./internal/fabricengine --tier 1` with `-run 'TestHostGit_|TestHostMerge_'`: the farm skipped both tests for want of the Landlock ABI, and the run on this machine passed both with every subtest.

### [MEDIUM] Three ungated executors do not state their guard

**Location:** `internal/fabricengine/destroy.go:1645`, `:1656`, `:1711`

**Issue:** The record's ruling `arbiter-r1-b52338` keeps the listed executors outside the `pathRequest` gate and says the fixer states in each one's doc comment the guard it meets in place of the gate.
The round-1 fixer report gives F4 no disposition.
The comments of `moveOwnRef`, `removeTentFile`, `replaceIndex` and `pushOwnBranchLeased` name a compare-and-swap, no-follow access, the caller's index lock and a lease.
`removeMergeState` and `writeDetachedHead` name no guard, and `resetIndexAndWorktree` says only that `confined` is the handle on the worktree.

## Rejected

- The merge-in HEAD check and the status read are two git calls, so a session could move HEAD between them. The session already chooses what its merge commit's tree holds through the index it writes, so the race gives it nothing further.
- `ResetMoving` returns a failure of `removeMergeState` after the branch has moved without saying so. It takes a non-regular file planted at a merge state name, and the behaviour is the same as before the round-1 fixes.
- The other callers of `MergeTree` compare the returned tree's SHA or read only the clean flag, so a tree left in the private object directory breaks none of them.
