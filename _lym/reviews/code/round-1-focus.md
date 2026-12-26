---
round: 1
focus:
  - "Liveness of the round loop (internal/boardengine/goalround.go RoundOf, newSinceEvaluation, workWaits; internal/loomcli/pawlwiring.go goalWorkGoes): walk each state where the goal is not reached, no limit is used up and no evaluation is due, and settle whether something still moves the work or tells someone. Include an evaluation that lands, halts or is cancelled without answering, an approved goal with no finished work, and a project that is its own beam versus one that is not."
  - "When an evaluation starts, against the record's `## When it starts`: what workWaits leaves out (parked entries, entries waiting on an operator step, unmarked open notes, other entry kinds) and what newSinceEvaluation counts or ignores. Settle whether each matches the record."
  - "The settling rules in internal/boardengine/goalevaluation.go (StandingOf, standingOfCheck, progressed, stalled): settle them over longer histories with 'not tried' answers, checks whose wording changed, accepted shoulds, pass-fail-fail sequences and a new approval. Ask whether 'comes first in the next round' and 'two evaluations in a row where no check went from failed to passed' hold as the record states them."
  - "What the code enforces against what only contracts/specs/board-policy-evaluation-spec.md asks: notes never tasks, every evaluator note carrying goal_need, answers given once after the notes, no source file changed. Check the board's refusal for the evaluation session that the spec claims, and the evaluation profile and darn recipe for an empty landing."
  - "Every path that turns a note into a task, or lists notes for triage, sweep or the autonomy module: does each honour can_wait until the goal is reached? Include merges, direct kind changes, and the operator-only exception."
  - "Text that describes the changed behaviour (role stencils, board-policy specs, way-forward messages, docs/overview.md, help text): does it agree with the code, including the stalled limit's way forward and notice closing, and the drained-beam steps and final report?"
  - "Tests against the changed paths: which of evaluation filing in the dobby, result telling, the drain gate, the stalled limit, the can_wait refusal and the board merge of evaluations is exercised by a test that would fail if it broke?"
---

Seeded from the decision record and a partial read of the diff; no finding is pre-judged.
