---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/pawlwiring.go#dropForkedAccounts
    summary: A drop that Unset wrote but CommitRecordsPaths failed to commit is never committed on a re-run, because the re-run finds no forked keys and returns before the commit.
    fix: "In dropForkedAccounts, replace the `if len(forked) == 0 { return nil }` early return so that, while the pair is unmarked, the function still commits the worktree beam.yaml when it has content to commit. Run configengine.Unset only when forked is non-empty. Then, whenever `fabricengine.AnchoredPathHasContent(location, configengine.ConfigFileRel(beamsetting.Module))` reports true, call the existing fabricengine.CommitRecordsPaths with the same arguments. StageAndCommit returns committed=false with no error for an unchanged tracked file (internal/gitrepo/gitrepo.go StageAndCommit, the `diff --cached --quiet` branch), so a clean re-run commits nothing. The content check is needed because `git add --` on a path that matches nothing fails, and a beam whose parent has no beam.yaml has none."
  - id: F2
    severity: LOW
    class: decision
    origin: handler
    location: internal/loomcli/pawlwiring.go#dropForkedAccounts
    summary: An account the operator sets in the pair between Worktree-Create and its first mark is dropped as a fork copy, and the change description's claim that no one can set a value before the drop does not hold.
    fix: "Two choices for the author. (a) Accept the window: Beam-Up runs right after Worktree-Create, so the window is open only while Beam-Up is halted. In that case, correct the third Design-decisions bullet of _lym/landing/summary.md so it says that a value set in the unmarked pair before its first mark is dropped too, and does not claim that no one can set one before the pair exists. (b) Close the window: drop a key only when its value in the worktree beam.yaml equals the value that file held at the commit the pair's records branch forked from. Unverified: which fabricengine read gives that fork-point content for a records path; ReadConfigChanges computes a fork point between two weft branches and may serve."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/landingshed/finalize.go#worktreeOwnBeamKeys
    summary: The config notice now skips beam.account and beam.task_account on every landing, task landings included, though only a beam's landing needs the skip after the drop.
    fix: "Either limit the skip of beam.account and beam.task_account to a beam's landing and keep naming them for a task's landing; unverified: whether Finalize's deps tell a beam's landing from a task's. Or keep the skip and replace the comment's reason above configChangeNotice ('each is the worktree's own setting') with one that holds for a task, whose own worktree files never decide either key, saying why a task's change to them is not re-applied to the parent either."
---

### [MEDIUM] A failed drop commit is never retried

**Location:** `internal/loomcli/pawlwiring.go#dropForkedAccounts`

**Issue:** `configengine.Unset` writes the file before `CommitRecordsPaths` runs.
When the commit then fails, for example on the weft write lock or a git error, the row halts with the removal on disk and uncommitted.
On the re-run, `OwnAccountFile` reads the edited file, finds neither key, and the function returns before it commits anything.
`fabricengine.MarkBeam` commits only `OriginRecordRel()`, so the beam's records branch keeps the parent's keys.
The edit lives only in the records worktree:
a push never carries it, and a reset or re-create of the records worktree from the branch brings the forked values back.

### [LOW] An operator-set account in the unmarked pair is dropped

**Location:** `internal/loomcli/pawlwiring.go#dropForkedAccounts`

**Issue:** The board entry keeps a key the operator set for the beam.
The pair exists from Worktree-Create on, while the drop waits for the first mark in Beam-Up.
`hubgeom.engineWorktreeKind` takes an unmarked pair as a beam once its board entry is a beam project (`internal/hubgeom/buttons.go` `pairIsBeam`).
So `lym claude account set` in that pair, or a `lym config beam --set account=…` there, writes the key into the worktree `beam.yaml`, and the first mark drops it as a copy.
The change description's third design decision reasons from "no one can set a value for the beam before its pair exists".
That reasoning does not hold, because the drop runs after the pair exists.
The window is open only while Beam-Up is halted after Worktree-Create, so the severity is low.

### [LOW] The notice skips the account keys for task landings too

**Location:** `internal/landingshed/finalize.go#worktreeOwnBeamKeys`

**Issue:** Only a beam's landing needs the skip:
after the drop, its tip lacks keys that its base and its parent hold.
A task's own worktree files never decide either key (`docs/reference/claude-accounts.md`, "A task's own worktree files never set either key").
A task's change to them can only be meant for the parent, which is the case the notice exists to name.
The notice now stays silent on it, and the comment's reason, "each is the worktree's own setting", is false for a task.
The board entry asks for no change to the notice.

## Rejected

- The `pawlengine/doc.go` lines describe the drop that the package does not implement (code-affected-set, LOW). Rejected: the package doc already describes Beam-Up in terms of what its seams do ("Beam-Up marks the pair a beam, spawns its push and regenerates the hub workspace"). The new sentence states the `MarkBeam` seam's contract in the same way. It is no rule that other code must follow, which is what PATTERN-code-conventions keeps out of `doc.go`.

## Focus verdicts

Each focus entry was driven, and none was departed from:

- **Creation paths.** `fabricengine.MarkBeam` has one production caller, the pawl `MarkBeam` closure. `lym beam create` reaches it only through the pawl run's Beam-Up. Between Worktree-Create and the mark, a worktree's creation only checks that its account resolves and picks nothing. No defect.
- **Operator-set keys.** F2.
- **Partial failure.** F1. A failure between the commit and the mark is handled: the re-run finds no keys and marks.
- **Mechanics.** A local-file key is left alone. A missing file gives no `OwnAccountFile` path, so nothing is dropped. An unparsable file halts with a named error. Unset leaves the file's other keys, keeps comments via `RemoveKeys` and never leaves a zero-byte file. The anchor-relative pathspec matches `CommitAnchoredPaths`. No defect.
- **Landing.** The records side is no merge participant (`internal/fabriccore/merge.go:22`), so no landing carries the drop or a later key to the parent. The notice's reach for task landings is F3.
- **Claims and docs.** The `Root-Cause:` trailer names the defect. The door `one-way` fits a change that deletes committed keys. The summary's reasoning is wrong in F2. No other doc is stale.
