---
verdict: CONTINUE
rationale: "Round 1 carries F1 (design, BLOCKING: a merged pull request is recorded as landed without the local parent holding the work) and F2 (design, MEDIUM: a deleted head branch stops the automatic landing); both are gating"
---

The decision rule asks for `CONTINUE` while the latest round carries a BLOCKING finding or a `design` finding at MEDIUM or worse.
Round 1 carries both: F1 and F2.

No finding was relabelled. F3 names `pattern/PATTERN-landing.md`; the review judged it as two texts that disagree and not as a broken constraint, so it keeps its MEDIUM `consistency` labels.
The review has no `## Focus departures` section, so there is none to ratify or reject.
