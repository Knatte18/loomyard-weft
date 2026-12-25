---
verdict: CONTINUE
rationale: "F2 is relabelled from consistency to design at MEDIUM: its entry shows the new sentence in pattern/PATTERN-cwd-resolution.md is false, since fabricengine calls lymcwd.Resolve in Unwire and readPrime, so the round carries a gating finding."
---

Departed finding: **F2**, class `consistency` to `design`, severity unchanged at MEDIUM.

F2's own entry shows that the delivered text is incorrect: the new sentence says three engines resolve no cwd, and it cites two calls in `fabricengine` that do.
The rubric puts an incorrect change under `design`.
`consistency` covers two parts of the change that disagree, or a departure from its own conventions, and F2 shows neither.

No other finding is relabelled.
F1, F3, F4, F5, F6 and F7 stay non-gating.
No finding is BLOCKING.

The review reports the code changes as sound.
Its common thread is that new lists and exception clauses claim more completeness than the code bears out, so the next round checks those claims as a set.
The review carries no `## Focus departures` section.
