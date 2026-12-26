# Decide what to take over from the study of Boris Cherny's way of working

`cherny-workflow-study-decisions` · Note · feature, claude, orch

Depends on: [`cherny-workflow-study`](design-cherny-workflow-study.md)

The report is `docs/research/cherny-workflow-study.md`.
The user note `cherny-workflow-followup` is the walk through it with the operator; this note lists what needs a yes or no.

1. **A weekly job that fixes flaky tests:** a recurring note whose task reads the `## Flaky test failures` lists of the landings and fixes the causes. 8 % of the landings since 2026-12-12 carry such a list. No code. Recommended.
2. **A written way to start and try the program:** a `verify` recipe in a goal project's repository, which the evaluation reads. It belongs in `goal-evaluation`, in the project `goal-driven-projects`. Recommended.
3. **One page with the threat model:** `docs/security.md`, short, with the risks the operator accepts now that the tent is gone. Recommended.
4. **A monthly check of docs against the code, and of studies that stand open:** two recurring notes, the second capped at ten studies. No code. Recommended.
5. **A trial of a shorter writer prompt:** first leave out passages that cannot apply to a run, then bench a short prompt on three landed tasks, about $23 in writes plus the judging. Recommended as a trial only.
