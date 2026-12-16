---
dispositions:
  - id: F13
    disposition: disputed
    ground: premise false
    rebuttal: "D2's sentence describes the arbiter's budget rules, which its prompt states in order, not RuleBudget alone. The prompt's second rule hands on a round whose every open BLOCKING entry is deferred while the accept is closed, before the rule that uses the continue. RuleBudget only reports which options are open: MayContinue true over a red gate with every finding deferred does not make the arbiter continue, since that round meets the hand-on rule first. So such a round goes to the parent at once, as D2 and the D2, D3 criterion say, and the criterion's test pins the arbiter's order on unchanged rules."
    evidence:
      - contracts/stencils/loom/loom-template-arbiter.md:212
      - contracts/stencils/loom/loom-template-arbiter.md:215
      - contracts/stencils/loom/loom-template-arbiter.md:216
      - contracts/stencils/loom/loom-template-arbiter.md:217
      - internal/arbiterstop/budget.go:44
      - internal/arbiterstop/budget.go:61
  - id: F14
    disposition: fixed-differently
    reason: "The entry is carried into Scope, a new part of D3, D2, D5, D6 (with D7 and D8 pointing at it), D10, D12, Auto-mode assumptions and the criteria, with the facts and their evidence in the support log. Three departures from the proposed fix. First, the run relay files the user note and holds the run at every level, not at full only: run machinery takes no level branch (D2), and a level compare outside stopclass breaks PATTERN-autonomy-table. Second, D6's channel for an `operator` item at full is an operator-marked Slack post (`slackengine.OperatorPostPrefix`), not a knock-off, since `KnockOffPrefix` is followed by a run slug and stop key that a board item lacks (internal/slackengine/knockoffmention.go:31). Third, the D3 criterion has the class checked in a sheddriver `classOf` row, because a dobbyengine flow test sets the class itself."
---

# Round 3 fixer-report — discussion

## Changes

- F13 — disputed; see `Disputed`. No change made.
- F14 — fixed differently (`_lym/discussion/decision-record.md`, `_lym/discussion/support-log.md`):
  - Scope In gains the operator-only step line (D3).
  - D3 gains a part on a run waiting on an operator-only step:
    - The driver's `classOf` classes a launch tenter refuses with `lym tenter approve` as its way forward as `operator-step`.
      A socket probe's `ErrRefused` keeps its class.
      The plan reads how a failed launch reaches the driver as a stop.
    - The run relay holds the run with `lym tender pause <slug> --hold <reason>`.
    - The run relay files one `user` note per halt with `lym board upsert`.
      The note's slug comes from the run and the halt key, checked first with `lym board get`.
    - The halt's knock-off is the Slack post, and a hold does not keep it back.
      The user note is the one channel while Slack does not reach the operator.
    - The pause cover keeps the stall chain off the held run.
    - The operator's way forward names `lym tender approve`, closing the note, `lym tender resume` and `lym loom resume`.
    - It bounds the run relay's board write to `user` notes, admitted by `lym board upsert`, and gives the rationale for running at every level.
  - D2: the stall chain bullet says a run its pause record covers gets no stall read, nudge, piecer start or chase.
    The `halts` changes list names the operator-only step.
  - D5: the run relay also files the user note on an `operator-step` halt.
    Its bound names the user note.
  - D6: every instruction to put an item to the operator names the channel by level.
    At `full` that is a `user` note and an operator-marked Slack post naming the commands, and the orch's chat does not count.
    The user note alone serves while the orch's slack button is off.
    At `halts` the orch puts the item to the operator in its pane.
    D7's operator line and D8's refusal way forward point at that rule.
  - D10's notice names the hold and user note both levels get.
  - D12's run relay line names the user note.
  - Auto-mode assumptions gain a D3 line.
  - Acceptance criteria:
    - a `classOf` row in `internal/sheddriver`;
    - a tier1 `internal/dobbyengine` flow test at `full` covering the post, the note, the hold reason, no nudge, piecer or chase, and no second note;
    - a Review D6 criterion for the orch role's channel rule.
  - Support log:
    - Round 3 line;
    - `Facts read for the operator-only step`, with evidence and the unverified points;
    - Q13;
    - a rejected alternative, filing the note at `full` only.

No test was added or changed in code, so no red-check applies.

## Self-check

- fix-consistency MEDIUM — the run relay's board write had no admission and D5's bound contradicted it: fixed (D3 bound names the `lym board upsert` admission; D5 bound names the user note).
- fix-consistency LOW — D10's notice left out the hold and the note: fixed.
- fix-consistency LOW — D6's `halts` clause pointed at D3's wrong rule: fixed (the orch puts it to the operator in its pane, as today).
- fix-consistency LOW — no criterion for the orch role's channel rule: fixed (Review D6 criterion).
- fix-consistency LOW — Auto-mode assumptions had no D3 line: fixed.
- fix-claims MEDIUM — the claim that a tenter refusal reaches no one ignored the orch's own classing: fixed (D3 and the support log name the orch's knock-off path).
- fix-claims LOW — a failed launch was stated to halt as a stop: fixed (D3 makes it a requirement on the launch path for the plan to read).
- fix-way-forward MEDIUM and fix-proposal MEDIUM 1, merged — after the resume the run stays halted: fixed (the way forward adds `lym loom resume` in the run's worktree).
- fix-way-forward MEDIUM 2 and fix-proposal MEDIUM 2, merged — the orch's Slack post fails while its button is off, and a knock-off misfits a board item: fixed differently.
  D6 uses an operator-marked post, not a knock-off, and names the user note as the one channel while the button is off.
  The proposal to narrow D6's rule to operator-only steps was not taken: the review's fix asks D6, D7 and D8 to name the channel, and at `full` an `operator` cell keeps the step for an operator who is not assumed present.
- fix-way-forward LOW and fix-proposal LOW, merged — a dobbyengine test cannot check the class: fixed (a `classOf` row in `internal/sheddriver`).
- fix-way-forward LOW — no named way to find a standing note: fixed (slug from the run and halt key, read with `lym board get`).

Every fork returned a report.

## Disputed

- F13, premise false.
  D2 states the arbiter's budget rules, which `contracts/stencils/loom/loom-template-arbiter.md:212-219` gives in order.
  Line 216 hands on a round whose every open BLOCKING entry is deferred and whose accept is closed, before line 217's continue rule.
  `RuleBudget` (`internal/arbiterstop/budget.go:44-61`) only reports the open options.
  A red-gate round with every finding deferred leaves `MayContinue` true there, yet the arbiter's prompt never reaches the continue for it.
  D2's sentence and the D2, D3 criterion hold on unchanged rules.

## Deferred

None.

## Rulings

None.
