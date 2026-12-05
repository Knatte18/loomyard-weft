---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: MEDIUM
    class: decision
    location: internal/orchcli/rolerequests.go:69
    summary: "The Goal's Bounds aim of about half the bytes an orch on a loomyard-like hub reads at start is still not met, and no added record entry accepts the shortfall. All four request keys may be set per task, so roleRequests renders every pointer on every hub. orch-role.md drops from 44,672 to 36,553 bytes and role-autonomy.md from 22,472 to 20,545 bytes before rows are left out, as the change description states."
    fix: "Leave the code in place and defer this finding to the run's parent, whose ruling the record lacks. The two choices: accept the reached figure as it stands, or keep the half-the-bytes bar and file a board note for a new task that makes further cuts, such as a per-task signal that renders a request pointer only for a run that sets the key. The record takes no new entry once Code-Review has begun, so the second choice is a board note, not a change to this task."
prior:
  - id: F1
    status: resolved
    answer: keyOn's Debug line now logs one attribute, key, rendered by configengine.KeyName(key.module, key.path).
  - id: F2
    status: resolved
    answer: roleRequestKeys now reads loomengine.MotifModule, loomengine.LoomModule, driftengine.ConfigModule, driftengine.KeyJudgeAskParent and the new loomengine DiscussionReviewAskParentKey, CodeReviewAskParentKey and NotifyParentOnKey; loomcli's parent-seat wiring and row notice reference the same constants, and rolerequests.go declares no module or key literal of its own.
  - id: F3
    status: resolved
    answer: role-autonomy.md's Knock-offs section now says per level who posts a stall left open, at full lym and at off or halts nobody, so the orch relays it itself as class 6.
  - id: F4
    status: resolved
    answer: The paragraph now names the causes it governs, the arbiter's hand-on, cause decision, cause stalemate, a review loop out of rounds and a design call; the bounce-budget, converged-Bouncer and parent-lock bullets match the base text word for word.
  - id: F5
    status: resolved
    answer: Every row of TestRenderRoleFile_RendersWhatTheWorktreeHasActive checks role-autonomy.md against AutonomyTableAt(tt.level) and role-autonomy-levels.md against AutonomyTable(), with literal header lines beside them.
  - id: F6
    status: open
    answer: No entry was added to the decision record since the previous round, so the held finding stays open and is carried as F1.
  - id: F7
    status: resolved
    answer: PATTERN-autonomy-table.md now names AutonomyTable filling role-autonomy-levels.md and AutonomyTableAt filling role-autonomy.md.
  - id: F8
    status: resolved
    answer: The on-demand-file test is folded into TestRenderRoleFile_RendersWhatTheWorktreeHasActive as its NilSeamsReadOffWithEveryRequest row, with the per-file checks run in every row.
  - id: F9
    status: resolved
    answer: The settablePerTask assertion is gone, and the test is renamed TestRoleRequestKeys_NameARegisteredKeyForEveryRequest with a matching file header.
---

### [MEDIUM] The byte aim of the Goal's Bounds is unmet and unruled

**Location:** `internal/orchcli/rolerequests.go:69`

**Issue:** Carried from round 1's F6, held by the parent.
`roleRequests` renders a request pointer whenever `settablePerTask` reports the key as one a task may set, and all four keys are, so every hub renders every pointer.
The sections themselves leave the role, but the role and autonomy file shrink by about 18% and 9%, short of the Goal's "about half".
The change description states the shortfall; the decision record holds no added entry that accepts it.

## Focus verdicts

- `internal/orchcli/rolerequests.go`: the one log line naming a config key renders it through `configengine.KeyName`.
  The file declares no module name or key path of its own; each comes from an engine constant (`loomengine.MotifModule`, `loomengine.LoomModule`, `driftengine.ConfigModule`, `driftengine.KeyJudgeAskParent`, and the three new `loomengine` key constants).
  A grep for the literal module names and key paths outside those engines finds only sites that predate this diff.
  Not a defect.
- `contracts/orchrole/role-autonomy.md` Knock-offs: an orch at `full` reads that lym posts a stall still standing after its chase, and leaves it open.
  An orch at `off` or `halts` reads that nobody posts it and relays it itself as class 6.
  This matches the knock-off row in `internal/stopclass/actions.go` (`off: none`, `halts: none`, `full: lym`), without relying on the rendered column.
  Not a defect.
- `contracts/orchrole/orch-role.md` escalations: the paragraph names the five causes it governs.
  For each, the record step, the verb and the closing `lym loom resume` that the base text spread over the bullets are kept, and so are the Code-Review in-scope rule and the board-note rule.
  The design-call bullet gains an explicit resume through the paragraph, which an escalation that paused the run needs anyway.
  The bounce-budget, converged-Bouncer and parent-lock bullets are unchanged from the base.
  Not a defect.
- `internal/orchengine/prompt_test.go`: every row checks the rendered `role-autonomy.md` against `AutonomyTableAt(tt.level)` and `role-autonomy-levels.md` against `AutonomyTable()`, as the base test did for `AutonomyTable()`, plus a literal header line for each file.
  Not a defect.

`lym gate test` on `internal/orchengine`, `internal/orchcli`, `internal/stopclass`, `internal/loomcli`, `internal/driftengine`, `internal/loomengine` and `contracts/stencils` passed at tier 0: 4025 passed, 0 failed.

## Rejected

- `_lym/landing/summary.md`'s Tests section still names `TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest` and says it pins a key "a task may set".
  F9's fix renamed the test and removed that assertion, so the claim is stale.
  It falls below BLOCKING and the file is not in this round's changes list, so the incremental rule bars a new finding; the writer should correct it before landing.
- `rolerequests_test.go`'s failure message prints the key as `%s.%s` rather than through `configengine.KeyName`.
  The key-name rule's enforcement scans production files, and a test failure message is no message a user or agent reads, so this is not raised.
