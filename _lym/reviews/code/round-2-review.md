---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    location: internal/configreg/configreg.go#CheckResult
    carries: F2
    summary: "D8 says the config check refuses an override outside its row's allowed verdicts, but the diff runs the check only on a write: a hand-edited file passes CheckLoad and every other check until a later write."
    fix: "Two choices for the run's parent. Accept the gap: the plan's Shared Decisions state the check runs on writes alone so a hand edit never stops a load, and the lookup reads a refused cell as unset with a warning; leave the code as it is. Or build what is missing: run dobbyengine.CheckAutonomyCells also from a read-only check path of the beam module (the one lym config runs over a module's stack without writing, and the hub reconcile's report), without making LoadConfig fail. Unverified: I did not find a read-only lym config check verb in internal/configcli, so the second choice needs one named first."
  - id: F2
    severity: LOW
    class: decision
    location: internal/hubgeom/tasksetting.go:101
    carries: F3
    summary: "For a slug the board lacks, parentOfChain marks the head place Entry, so LookupAutonomyCells skips it and a beam read under its own name without a board entry never reads its own beam.yaml, though its parents' files are read."
    fix: "Two choices. Accept the gap: a beam is a board project entry in the normal flow, and the board path (TaskSettingChainFromBoard) already reads a beam's file. Or build what is missing: have parentOfChain mark a head whose worktree is a beam in a way LookupAutonomyCells can tell from a task head, then add a row to TestLookupAutonomyCells or hubgeom's TestAutonomy for a beam read under its own name with no board entry. Unverified: how a head's kind can be read from the worktree alone, since the board is the source of Kind and Beam."
prior:
  - id: F1
    status: resolved
    answer: "operatorSettles in internal/shedadapters/bouncer.go and the accept line of decideVerbs in internal/shedadapters/bouncerdecision.go now name the accept-held override, a beam.yaml that does not read and an unread beam.autonomy value, the three causes of HardCapOperatorAlone. internal/arbiterstop/heldround.go names the beam.autonomy value too. TestBouncer_HardCapAwaitsOperator asserts the unread-level wording on every row that awaits the operator."
  - id: F2
    status: open
    answer: "Held by the parent; no entry was added to the decision record, so nothing settles it. Carried as F1."
  - id: F3
    status: open
    answer: "Held by the parent; no entry was added to the decision record, so nothing settles it. Carried as F2."
  - id: F4
    status: resolved
    answer: "ResolveCells in internal/stopclass/cells.go now tests len(reading.Unread) > 0 before the override case, so an unread place never leaves a Source and sets UnreadPlace when the verdict differs from the shipped one. TestAutonomyView_CarriesTheResolvedCells asserts the unread place and an empty source for accept-held at full, and the source line on a reading with no unread place."
  - id: F5
    status: resolved
    answer: "renderAutonomyPage in internal/boardengine/autonomypage.go adds the did-not-read notice with the way forward when !modes.RootCells.Read, and BeamModes in internal/hubgeom/beammodes.go sets Read from the root's reading. TestRenderToDisk_ShowsTheHubSettingsRows pins the notice."
  - id: F6
    status: resolved
    answer: "pattern/PATTERN-autonomy-table.md, deliversBatchedAt in internal/dobbyengine/reportflush.go and tidyRemovesNotes in internal/dobbyengine/tidy.go now say the row's unread verdict."
  - id: F7
    status: resolved
    answer: "internal/slackcli/doc.go no longer says the relay bounds the orch's own creel posts to the SLACK program."
---

### [MEDIUM] Config check runs on a write alone (carried)

**Location:** internal/configreg/configreg.go#CheckResult
**Issue:** The finding stands as in the previous round. A hand-edited override outside its row's allowed verdicts passes the load and the read-side checks until a later write, which D8 can be read as refusing. The parent holds the ruling, and no entry has been added to the decision record since.

### [LOW] A beam read under its own name without a board entry skips its own beam.yaml (carried)

**Location:** internal/hubgeom/tasksetting.go:101
**Issue:** The finding stands as in the previous round. `parentOfChain` marks the head place `Entry` for a slug the board lacks, so `LookupAutonomyCells` skips it. The parent holds the ruling, and no entry has been added to the decision record since.

## Rejected

- The new unread-level text in `decideVerbs` has no assertion of its own. The brief's static prose is exempt from test coverage, and the `Reason` assertion covers the shared cause list.
- `internal/loomcli/wiring.go` drops a scratch-dir comment in commit 98ac167d2 and the changes file does not list it. The commit is a comment-only deletion with no effect on behavior.
