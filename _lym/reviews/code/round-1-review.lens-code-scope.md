```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the decision record, in both directions.

**Decisions.** The record holds only a `## Goal`, with no `Added after Discussion` entry.

| # | Goal point | Built by |
|---|---|---|
| G1 | Goal and checks under fixed headings, so each run in the beam reads them in the project record | C1. **Partly built, F1** |
| G2 | Check has an id, must or should, and either a command with a result or do and see | C1 |
| G3 | Only the operator changes a check once the goal is approved | C2 |
| G4 | The orch may accept a should when an independent agent agrees, recorded for the final report | C3 |
| B1 | Typed fields for hours, runs and evaluations | C4 |
| B2 | Code counts and holds them | C4, C5 |
| B3 | Running tasks land first, no new one starts, orch and operator hear which limit | C5, C6. **Undeclared exemption, F2** |
| B4 | As many tasks as the orch wants between evaluations | No cap on tasks is added. The spec states it. |
| A1 | Approval recorded, only the operator gives it | C2 |
| A2 | The `feature-note` row answers `orch` in triage, draft offers and release | C7 |
| A3 | Opens the row for no entry outside the project | C7 (`Goals.Of` walks project links upward only) |
| Z | A project with no goal works as today | Holds by scope: every new path is gated on `GoalStands`, a set budget or an approval. C6 also moves the board read ahead of the `max_runs: 0` return, which B3 forces. |

**Changes**

| # | Change | Traces to |
|---|---|---|
| C1 | `goal.go` parser, `lym board goal`, the goal spec, the policy topic | G1, G2 |
| C2 | `approve-goal [--withdraw]`, `checkGoalChanges`, `keepGoalFacts`, `goalWrite` | G3, A1. Withdraw follows from "while it stands". |
| C3 | `accept-check`, `goal_accepted` | G4 |
| C4 | `budget`, `evaluation`, `goal_runs`, counting in `ClaimRunStart` | B1, B2 |
| C5 | `StartRefusal`, start guard `Budget`, `claimFreshStart` refusal, dobby hold | B2, B3 |
| C6 | `reachedbudget.go`, `budget_told`, `GoalBeam` | B3 |
| C7 | `goalOpens`, `Reading.GoalApproved`, triage, `judgeTriageRelease`, `releaseplan.go` | A2, A3 |
| C8 | Replay fields, `entrymerge` `Field.Join`, `cloneTasks`, `actionentry.go`, `events.go` | Forced by the new stored fields. The join is forced by B2 across machines. |
| C9 | `overview.md`, package docs, `beam-triage-spec.md`, `board-policy.md`, sole-parsers line, specs registration | Forced by C1 to C7 |
| C10 | Upsert help: opening sentence dropped, `status` folded into the string line; ratchet 1416 to 1415 | Forced by adding the `budget` and `evaluation` help lines to a length-ratcheted file |
| C11 | New tests and rows | Forced by C1 to C8 |
| C12 | `replay_test.go`: `withParked` comment changed to `withParkedgives` | **None, F3** |

**Findings**

**F1. MEDIUM, `scope`, `contracts/specs/board-policy-goal-spec.md` (section `## The approval`)**
- **Summary:** a goal or check the operator changes after the beam's project record exists never reaches that record. Runs in the beam then go on reading the old checks, against G1. Nothing in the diff carries the change over or tells anyone to.
- **Evidence:**
  - `internal/boardengine/runlock.go:72-78` says a held project's scope "then changes only through that record". It adds that a body edit made after a goto back to Preflight "never reaches the record, since Record-Write keeps the record it finds".
  - `internal/boardengine/runlock.go:254` lets the operator's or an orch's body edit through on the board.
  - `internal/boardengine/goalapproval.go` `ApproveGoal` tells the operator to change the body with `lym board upsert`, and the spec's approval section names no record step.
  - `contracts/stencils/loom/loom-directive-project-record.md:17-20` has members read the record, amended by `lym loom decision add <beam-slug>` or `decision replace <beam-slug>`.
- **Fix:** add a line to `## The approval`: once the beam has its project record, a change the operator makes to the goal or a check is also recorded there by the beam's orch, with `lym loom decision add <beam-slug>`.

**F2. LOW, `scope`, `contracts/specs/board-policy-goal-spec.md` (section `## The budget`)**
- **Summary:** the record says that at a limit "no new one starts", and the spec says "no new one starts, whoever starts it". The code exempts front tasks from both the hold and the count, and the spec does not say so.
- **Evidence:** `internal/boardengine/goalbudget.go`, `StartRefusal` (`task.Kind != KindTask || task.Front`) and `countGoalRun`. Only `docs/overview.md`, in the dobby passage, says "a front task still starts".
- **Fix:** state the exemption and its reason in the spec's budget section: a front task still starts and is not counted, since a running task may need it to land.

**F3. NIT, `scope`, `internal/boardengine/replay_test.go` (comment above `withParked`)**
- **Summary:** an unrequested edit broke an unrelated comment: "withParked gives" became "withParkedgives".
- **Evidence:** the diff hunk at `replay_test.go` `@@ -142,7 +143,16 @@`.
- **Fix:** restore the space.

No other change lacks a decision, and no goal point is wholly unbuilt.

**Tool calls** (6, no throwaway repository created)
1. Decision record, commit messages and diff stat: my context held only a summary of them.
2. Goal spec, `goalbudget.go`, `reachedbudget.go` and small diffs: summarized only. The output was cut off.
3. `goal.go` verbs, `goalapproval.go` and a search for users of the recorded facts: summarized only.
4. Spec end, the rest of `goalbudget.go` and small diffs: the part call 2 cut off.
5. `overview.md` diff, the body of `reachedbudget.go` and users of the project directive: summarized or cut off.
6. Spec budget lines, `ProjectRecordHeld` and mentions of the project record: needed to settle whether an approved change reaches the record.
