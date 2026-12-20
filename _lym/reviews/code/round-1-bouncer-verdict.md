---
verdict: CONTINUE
rationale: "Round 1 carries three design findings at MEDIUM (F1 result frame has no byte bound, F2 farm-named paths can write into .git, F4 the dropped-files line is untested), so the loop has not converged"
---

The latest round holds 11 findings: no BLOCKING, 6 MEDIUM, 4 LOW and 1 NIT.
F1, F2 and F4 are design class at MEDIUM, which the decision rule gates on.
F3 (decision), F5 and F6 (consistency) are MEDIUM and not gating.
F7, F8 and F9 are design class but LOW.
No finding is relabelled.

F3 is a choice the review leaves to the run's parent: accept and state the bound on ignored writes, or name them.

Focus departure, ratified: the chunk-buffer bound is reported to hold (about 88 MiB of a 128 MiB bound), and the frame that can overflow is the result frame, so filing F1 at `cmd/lym/farmjob.go` answers the question where the fault sits.
The older-peer case being settled by the existing version check is accepted as well.
