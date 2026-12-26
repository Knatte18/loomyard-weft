# Leave out darn prompt passages that cannot apply to the run

`darn-prompt-fitting-passages` · Task · enhancement, darn, stencil · running · Code-Burler-Review

Grounds: `docs/research/cherny-workflow-study.md`, item 5, its first part only. The operator left the choice to the orch on 2026-12-26.

The writer prompt of a run that only writes a report held about 550 words on test measurements and .NET test projects and about 380 on how to write tests, none of which could apply.

## The change

- Render a passage only where the run can meet its case, judged from what is known when the prompt is rendered: the profile, the entry's labels and the hub's language rows.
- Candidates are the measurement rules, the .NET lines on a hub with no .NET row, and the test rules in a run that only writes a report.
- When it cannot be known at render time that a passage is irrelevant, it stays. An entry that asks for gate measurements still gets the measurement rules, whatever its profile.
- Drop or weaken no rule, and reword none beyond what the split needs.

The change description gives the prompt's word count before and after for a study, an ordinary Go change and a bug.

The bench of a shorter prompt is not part of this.
