```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal items. The record has no `Added after Discussion` entries.

**Per decision: the changes that build it**
- **Goal, overall: raddle prefers fewer, larger tasks.** Built by C1 through C5 together.
- **(1) Serial parts on the same packages are merged unless too large for one run.** Built by C1 (stencil) and C2 (orch approval text).
- **(2) Mechanical or scripted work is never split by step count.** Built by C3 (stencil bullet and the size rule) and C2.
- **(3) The proposal states the run count and the per-run overhead.** Built by C5: the stencil bullet, the spec's `cost.line` wording and the `cost-runs` check. The overhead is asked for in the stencil and the spec but not checked; the entry asks only that it be stated, so this is covered.
- **(4) A default upper bound on parts, raised only with a stated reason.** Built by C4: the `partsBound` constant, the `parts_reason` key and the `parts-over-bound` check. A fixed default raised by `parts_reason` matches "raised only with a stated reason".

**Per change: the decision it traces to**
- **C1:** stencil `raddle-template-agent.md:57`, "Parts that must run in series on the same packages stay apart only when…". Traces to (1).
- **C2:** `orch-role.md` approval text, "Name a merge where parts that must run in series… or where mechanical work… is split by its steps". Traces to (1) and (2), on the approval side of the same raddle split. It is in scope.
- **C3:** stencil `:64-67`, "Never split mechanical work by its steps", and the change at `:140` to "a rewrite by hand…, never the lines a tool moves or writes". Traces to (2): sizing by the tool's lines keeps the darn cut from forcing a split.
- **C4:** stencil `:68-70`; spec `parts_reason` key and `parts-over-bound` check; `check.go` `partsBound` and `partCount`; `proposal.go` `PartsReason`; the `proposal_test.go` `PartsReason` row; `check_test.go` rows `PartsPastTheBound`, `PartsPastTheBoundWithAReasonPass` and `addParts`. Traces to (4).
- **C5:** stencil `:71-74`; spec `cost.line` wording and `cost-runs` check; `check.go` `runCountPattern` and the `costLines` branch; `check_test.go` row `ProposalCostLineMisstatesTheRunCount`. Traces to (3).
- **C6:** Raddle-File skips both new checks: the `Filing` guard in `partCount` and `costLines`, the spec's Raddle-File sentence, the `BoardContext` doc, and the widened and renamed test row `ApprovalChecksSkippedWhileFiling`. Forced by C4 and C5, so a stored approved proposal still files.
- **C7:** fixture cost lines in `raddleparser/fixture_test.go`, `loomshed/raddlecheck_test.go` and `loomcli/raddleverbs_test.go`, plus the `p.Cost.Line = "3 runs"` line in the `SlugFiledTwice` row. Forced by C5, since the existing valid fixtures would now fail `cost-runs`.
- **C8:** `raddleparser/doc.go` lines and the spec example `"1 run of one arras part…"`. Forced by C4 and C5 as docs the change makes stale.

**Findings**

None. Every change traces to a goal item or is forced by one, and every goal item has a change that builds it.

I made no tool calls and created no throwaway repositories.
