```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions** (from the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** Check whether `lym beam create` copies `task_account` into the new beam's `beam.yaml`.
- **G2:** If it does, the beam leaves the key out unless the operator set one for it, so it reads the prime's value.

**Changes and what each traces to:**
- **C1** (`internal/loomcli/pawlwiring.go`: `dropForkedAccounts` and its call in the `MarkBeam` closure) traces to G2, and builds G1's answer: the copy is real, through the records-branch fork.
  - Dropping `beam.account` as well is forced by G2. `lookupAccountWithPlace` reads a beam place's `task_account` and then its `account` (`internal/dobbyengine/tasksetting.go`, the `keys` loop). A forked `account` would hold the beam's tasks just as a forked `task_account` would, so they would not read the prime's.
  - The operator-set exception in G2 is built by leaving a marked pair alone (`origin.Beam`) and leaving keys the local file holds.
- **C2** (`internal/landingshed/finalize.go`: `worktreeOwnBeamKeys` and the notice skip) is forced by C1 for beams. A beam's landing runs Finalize with the shared `landingDeps` `ConfigChanges` seam (`internal/loomcli/sharedbootstrap.go:482`, `internal/loomcli/landingdeps.go:322`). After the drop, the beam's tip lacks keys that its base and its parent hold, so the notice would name them. For task worktrees it reaches beyond what C1 forces; see finding 1.
- **C3** (`docs/reference/claude-accounts.md`) is forced by C1 and C2; the doc states the new behavior.
- **C4** (`internal/pawlengine/doc.go`, `internal/pawlengine/deps.go`) is forced by C1: doc comments on the changed seam.
- **C5** (`TestPawlDeps_MarkBeamDropsTheAccountsTheBeamForkedWith`, and the renamed row in `TestFinalize_ConfigChangeNotice`) is forced by C1 and C2.

**Decisions and what builds each:**
- **G1** is built by C1's premise; the summary and the `Root-Cause:` trailer state the answer.
- **G2** is built by C1, with C3 and C4.

**Findings**

1. **LOW, scope.** `internal/landingshed/finalize.go:11` and `:32` of the piece (`worktreeOwnBeamKeys` and the `slices.Contains` skip): the notice now drops `beam.account` and `beam.task_account` for every landing, task landings included, not only beams.
   - Only a beam's landing needs the skip, because only a beam's run drops forked keys. A task's own worktree files never decide either key (`docs/reference/claude-accounts.md` line 88, "A task's own worktree files never set either key"). So when a task's change to them is meant for anything, it is meant for the parent, which is the case the notice exists to flag.
   - The board entry asks for nothing about the notice.
   - Evidence: `internal/landingshed/finalize.go` `configChangeNotice` (key loop); `internal/loomcli/landingdeps.go:320-323` (the same seam serves every run).
   - Fix: limit the skip of the two account keys to a beam's landing, or record why task landings drop the notice for these keys too.

No throwaway repositories created.

Tool calls:
- Grep of `internal/loomcli` and `internal/pawlengine/doc.go` for the landing deps' callers: to learn whether a beam's landing runs Finalize's config notice, which the manifest did not cover.
