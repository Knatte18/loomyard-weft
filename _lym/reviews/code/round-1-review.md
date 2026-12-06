---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/raddleparser/check.go#missingDependencies
    summary: depends-missing passes a part whose cost_line names the overlapping task's slug, an exemption the board entry does not state
    fix: "Leave the code in place and defer to the run's parent, who rules on the exemption. Choice one: accept the cost_line escape as the way the stencil's existing leave-the-edge-out allowance reaches the check. Choice two: drop the slugNamed clause from missingDependencies in internal/raddleparser/check.go, the 'and the part's cost_line does not name its slug' clause from the depends-missing entry in contracts/specs/raddle-proposal-spec.md, the OverlapNamedInTheCostLinePasses row of TestCheck, and the cost_line sentences in contracts/stencils/raddle/raddle-template-agent.md's edge passage."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: contracts/stencils/raddle/raddle-template-agent.md:87
    summary: The stencil's edge passage drops the rule to tell the operator which edge was left out and why, which the board entry did not ask to change
    fix: "In contracts/stencils/raddle/raddle-template-agent.md, in the passage on leaving an edge out, keep the new cost_line sentences and restore the dropped rule: after 'Then name the other task's slug in the part's `cost_line` with the reason:' block, add the line 'and tell the operator which edge you left out and why.' or fold 'and tell the operator which and why' back into the sentence 'or when the other task removes what the part builds on.'"
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/raddlecontext.go:60
    summary: A run in flight whose changed paths cannot be read adds no paths with no log, so depends-missing silently passes a part that overlaps it
    fix: "In raddleBoardContext, internal/loomcli/raddlecontext.go, take the whole readPeerLine(location, task.Slug) result; when its Unreadable list is non-empty, log it with logger.Warn(\"loomcli: read a run in flight's changed paths\", \"slug\", task.Slug, \"unreadable\", line.Unreadable), as readStoredProposal logs its failure, then append line.ChangedPaths as now. Add a line to the Paths sentence of the context's doc comment saying a run whose changes cannot be read, such as one on another machine, adds no paths and is logged."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/raddlefile_test.go#TestMergeKeepsFiledDecisionIDs
    summary: No row pins that a sibling the merge also removes does not hold a decision id, the branch that keeps the guard from losing a record
    fix: "Add one row to the tests table of TestMergeKeepsFiledDecisionIDs in internal/boardengine/raddlefile_test.go: name SiblingRemovedInTheSameMergeHoldsNothing, parts part(\"plan-a\", \"D1\"), part(\"plan-b\", \"D2\"), part(\"plan-c\", \"D2\"), removeSlugs []string{\"plan-b\", \"plan-c\"}, wantLost \"D2\"."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md:42
    summary: The change description says the merge rule compares decision ids only within one Sketch, but the kept entry's record counts whatever Sketch filed it
    fix: "In _lym/landing/summary.md, replace the Design decisions bullet that opens 'The merge rule compares decision ids only within one Sketch' with: 'The merge rule compares a removed part's decision ids with the records of the other entries its Sketch filed and with the kept entry's record, whatever Sketch filed that one, since the way forward stores the ids on the kept entry. A kept entry of another Sketch whose record holds a same-numbered id therefore passes. It weighs only open entries the raddle store lists as filed parts, and leaves a merge of other entries alone.'"
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/raddleparser/check.go#partSizes
    summary: cost-line-sum runs at Raddle-File, so a proposal approved before this change with an old cost_line form is refused after its approval
    fix: "In partSizes, internal/raddleparser/check.go, skip the cost-line-sum findings when c.board.Filing is true, keeping darn-over-size; update the doc comment of partSizes and the line 'Raddle-File runs every check but `depends-landed` and `depends-missing`' in contracts/specs/raddle-proposal-spec.md to name `cost-line-sum` among the skipped checks, and add c.board.Filing to the EdgeChecksSkippedWhileFiling row's setup with a cost_line that states another sum."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/raddleparser/check.go#missingDependencies
    summary: depends-missing follows depends_on only through the proposal's parts, so a part ordered after a task through a board task's own edge is refused
    fix: "Add a DependsOn []string field to raddleparser.BoardEntry in internal/raddleparser/check.go, fill it from task.DependsOn in raddleBoardContext in internal/loomcli/raddlecontext.go, and let reachable follow a board entry's DependsOn when a slug names no part; add one TestCheck row where part-a depends on a board task whose DependsOn names the overlapping task, expecting no finding."
---

### [MEDIUM] depends-missing exempts a part whose cost_line names the task

**Location:** `internal/raddleparser/check.go#missingDependencies`
**Issue:** The board entry asks to refuse a part with no `depends_on` edge to open work that changes one of its packages, and names no exemption.
The diff lets a part pass when its `cost_line` names the task's slug (`slugNamed`), so any mention of the slug silences the check.
The change description owns this as the writer's own call (summary lines 32-34); the record carries no entry for it.
The call mirrors the stencil's existing allowance to leave an edge out, so removing it is the parent's ruling, not a fixer's revert.

### [MEDIUM] The stencil drops "tell the operator which and why"

**Location:** `contracts/stencils/raddle/raddle-template-agent.md:87`
**Issue:** The line `or when the other task removes what the part builds on, and tell the operator which and why.` loses its second half; the new text only asks for the slug in `cost_line`.
The board entry asked for checks, not for the operator to stop hearing about an edge left out.

### [MEDIUM] An unreadable run in flight drops out of depends-missing with no trace

**Location:** `internal/loomcli/raddlecontext.go:60`
**Issue:** `readPeerLine(...).ChangedPaths` is taken and the line's `Unreadable` list is discarded.
A run whose worktree is absent, as on another machine, or whose git read fails, adds no paths, so the check passes an overlapping part.
The stored-proposal read beside it logs its failure (`readStoredProposal`), so this path is also inconsistent with its neighbour.

### [MEDIUM] No row pins a sibling removed in the same merge

**Location:** `internal/boardengine/raddlefile_test.go#TestMergeKeepsFiledDecisionIDs`
**Issue:** `checkMergeKeepsDecisionIDs` skips a holder the merge also removes (`raddlestore.go`, the `holder != kept && slices.Contains(removeSlugs, holder)` branch).
If that branch broke, removing `plan-b` and `plan-c`, both holding D2, would pass and lose D2's record, and every existing row would still pass.

### [LOW] The change description misstates the merge rule's Sketch scope

**Location:** `_lym/landing/summary.md:42`
**Issue:** The summary says ids are compared only within one Sketch; the code and `internal/boardengine/doc.go` count the kept entry's record whatever Sketch filed it.
A kept entry of another Sketch whose record holds a same-numbered id masks a lost id.

### [LOW] cost-line-sum refuses an already approved proposal at filing

**Location:** `internal/raddleparser/check.go#partSizes`
**Issue:** Only the two edge checks skip a filing run.
A proposal approved before this lands, with a `cost_line` in an old form, is refused at Raddle-File with a way forward that reopens the approval.

### [LOW] depends-missing ignores the board's own edges

**Location:** `internal/raddleparser/check.go#missingDependencies`
**Issue:** `reachable` follows only the proposal's parts, and `BoardEntry` carries no `depends_on`.
A part that depends on board task X, which depends on overlapping task T, is refused for T although the board already orders it after T.

## Rejected

- `ReadRaddleStore` on every merge refuses unrelated merges when one store.json is corrupt (correctness 5): a corrupt store.json is already broken state whose error names the restoring checkout, and every other raddle read refuses on it too.
- The research README and preamble name `raddle-proposal-checks` (handler, "Names of the tooling"): this repository is the tooling, and the index's established outcome form cites the acting entry's slug, as the line already did for `raddle-stencil-tune`.
- The slug check has no code change (focus): `slug-invalid` through `ValidateEntrySlug` and `ValidatePairSlug`, with `slug-taken` for a collision, already refuses at propose and approve what the board refuses, and predates the split the study cites.
- Raddle-File skipping `depends-landed` and `depends-missing` (focus): the entry places the checks after Raddle-Write and has them refuse back to the writer; the approval's checks ran them, and no other path files without `CheckRaddleProposal`.
- `"D1"` reported as cut against a `D10` bullet, and `"12,34 changed lines"` read as 34: each is still refused; only the message wording differs.
