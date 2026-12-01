---
verdict: CONTINUE
rationale: "Round 1 carries one BLOCKING design finding (F1) and four MEDIUM design findings (F2, F4, F5, F6); no finding was relabelled."
---

F1 is BLOCKING: a GOROOT send that fails part-way still ends with `FrameGoEnd`, so the farm can keep a partial Go distribution.
F2, F4, F5 and F6 are MEDIUM design findings, so each also gates the round.
F3 is MEDIUM of class `decision`, which does not gate; its ruling belongs to the run's parent.

The review carries no `## Focus departures` section, so there is nothing to ratify or reject.
No finding cites a PATTERN entry.
