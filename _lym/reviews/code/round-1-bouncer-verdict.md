---
verdict: CONTINUE
rationale: "Round 1 carries BLOCKING design F1 (a park lift in releaseUnparkedRaddleParts releases beam-shape parts before their beam exists) and MEDIUM design F2 (the lift also releases a filed part set back to draft by hand); F3 (MEDIUM decision) and F4 (NIT consistency) are non-gating. No relabels; the review has no Focus departures section."
---

Round 1 is the first round, with no prior ledger.

Gating findings in the latest review:

- **F1** — BLOCKING, `design`, `internal/boardengine/raddlefile.go#releaseUnparkedRaddleParts`: a beam-shape filing (`ReleaseParts` false) leaves its parts draft until step 4's `CreateBeam`; a park lifted in that window releases them under the parent. Any BLOCKING finding means CONTINUE.
- **F2** — MEDIUM, `design`, same function: the selection (draft before and after, park lifted, listed in `Filed`) also releases a part the operator set back to draft by hand and parked later. That goes beyond the Goal.

Non-gating:

- **F3** — MEDIUM, `decision`, `internal/boardengine/replay.go:613`: a lift and a filing that meet only in a cross-machine replay leave the part draft. This is left to the author to choose, so it does not gate.
- **F4** — NIT, `consistency`, `internal/loomshed/raddlefile.go:615`: the wording of the notice.

No finding was relabelled. None of the findings cites a `PATTERN.md` entry, so the constraint rule does not apply. The review carries no `## Focus departures` section, so there is nothing to ratify or reject.
