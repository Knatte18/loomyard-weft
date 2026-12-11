---
verdict: CONTINUE
rationale: "Round 1 carries a BLOCKING design finding (F1, bare config key name all_targets) and a MEDIUM design finding (F2, a failed push stops the preset and misreports a committed module); no finding is relabelled and the review has no focus departures."
---

F1 and F2 each keep the loop open under the decision rule.

F3 is a MEDIUM `decision` finding, so it does not gate.
It asks the run's parent to rule whether the farm keys are outside the preset's scope, and the review recommends accepting the omission.

F4 and F5 are LOW and do not gate on their own.
