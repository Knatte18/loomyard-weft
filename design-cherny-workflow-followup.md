# Go through the study of Boris Cherny's way of working and choose what to take over

`cherny-workflow-followup` · Note · user, claude, orch · done

## The step

1. The orch gives a short summary in chat of `docs/research/cherny-workflow-study.md`: the habits worth taking over, what each gives and costs, and its recommendation.
2. The operator says yes or no to each one.
3. The orch makes tasks of those with a yes. What belongs to goal-driven projects goes into project P2, `goal-driven-projects`.
4. The orch updates the report's status and closes this note.

If the study finds nothing worth taking, the orch says so, and the note is closed on the operator's word.

## The choices

1. **A weekly job that fixes flaky tests:** a recurring note whose task reads the `## Flaky test failures` lists of the landings and fixes the causes. 8 % of the landings since 2026-12-12 carry such a list. No code. Recommended.
2. **A written way to start and try the program:** a `verify` recipe in a goal project's repository, which the evaluation reads. It belongs in `goal-evaluation`, in the project `goal-driven-projects`. Recommended.
3. **One page with the threat model:** `docs/security.md`, short, with the risks the operator accepts now that the tent is gone. Recommended.
4. **A monthly check of docs against the code, and of studies that stand open:** two recurring notes, the second capped at ten studies. No code. Recommended.
5. **A trial of a shorter writer prompt:** first leave out passages that cannot apply to a run, then bench a short prompt on three landed tasks, about $23 in writes plus the judging. Recommended as a trial only.
