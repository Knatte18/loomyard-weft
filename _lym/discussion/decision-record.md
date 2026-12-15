## Goal

```markdown
Imported from [issue #469](https://github.com/Knatte18/loomyard/issues/469).

`lym loom lint-pattern` headroom check disagrees with `lym gate test` and fails a merge that neither side breaches.

What happened: Parent-Align halted `blocked` (`anomaly: escalation-to-human`) because the fixer found that merging the parent into the task branch pushes `PATTERN.md` past the headroom line.
Each side was under the line before the merge (task branch at 15561 bytes, parent at 15563, from a base of 15393, line at 15564).
The merged file is 15731 bytes, under the 16384-byte hard cap.
The fixer's report:

> `lym loom lint-pattern` fails from either base, the new merge base 3f71fd290 or the aligned tip 90a3bca: "overview grew to 15731 bytes from 15563, past the 15564-byte headroom line; cut 167 bytes". `lym gate test` lints only the working tree against HEAD, so it passes (tier0 and tier1 over hubview, viewcli, boardcli, boardengine, reportengine, runproc, viewconfig, hubboard, pattern and cmd/lym all pass). The verify gate does run the headroom lint from the merge base, and it would refuse the branch.

Why it is abnormal:
- The headroom lint measures growth against a base, so two branches that each add a little pass alone and fail when merged.
  Nothing a run can do before the merge predicts this, and the fix is another party's cut.
- `lym gate test` lints against HEAD and passes, while the verify gate lints from the merge base and refuses.
  A run gets a green gate and then a refusal at landing.
- The halt left the run to the parent for a decision about a lint finding that is not a defect in the task's own change.

What to do: make the headroom lint judge the merged tree against the hard cap when the growth comes from a parent merge, or have Parent-Align's fixer rebase the base so a merge's combined growth is not charged to the task.
Make `lym gate test` run the same base comparison the verify gate does, so the disagreement surfaces earlier.

Provenance: hub-view-board-cost/loom-halt-3.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - merge-parent-task-charged-merge-growth (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-cc85c2 -->
- Ruled by arbiter on 2026-12-15, on finding F1, at round 1 at Code-Bouncer of run lint-pattern-headroom-merge-base: Accept the gap: the goal covers a task's merge of its own parent branch, so a beam's merge task stays measured against the headroom line and cuts the combined growth itself; this run changes nothing for it.
  Follow-up work outside the run, filed as the board note lint-pattern-hea-followup-cc85c2 (Headroom lint charges a beam's merge task for the growth its merge of the beam's parent brings in).
<!-- /lym:ruling arbiter-r1-cc85c2 -->
