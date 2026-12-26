# Leave out darn prompt passages that cannot apply to the run

The darn writer's prompt carried rules that some runs can never use:
how to write tests, in a run that only writes a report,
and how to handle a test project that ran no test, on a hub where no run reports one.
Both are now rendered only where the run can meet the case.
No rule is dropped or reworded.

- The test economy and loosened-check rules are left out of a dossier run,
  and of a run with `darn.report_dir` set whose entry has `research` as its only type label.
- The lines on a project that ran no test are left out unless a declared test level counts with `vstest`.
  A hub with no config for its test levels keeps them.

## Design decisions

- The measurement rule stays in every writer's prompt, a study's included.
  An entry's body or a later addition can ask for measurements, and its labels cannot rule that out.
- A passage is left out only when the run's config, the entry's labels or the hub's test levels rule its case out.
  Unknown labels leave nothing out.
- Whether a passing run names a project that ran no test is now declared per counter kind in `internal/langtable`,
  so the prompt and the test run's notice read the same fact.

## Prompt size

Word counts of the stencil texts, before and after, on a hub with no .NET row, for the Claude writer that runs its own verify.
Comments, markers and the values filled in per run are not counted.

| Run | Before | After |
| --- | --- | --- |
| Study that commits a report | 4388 | 3814 |
| Ordinary Go change | 3694 | 3647 |
| Bug | 4142 | 4095 |

A writer whose verify run has a cold fixer drops 73 words for the skipped-project lines, against 47 in the table.

## Merge danger

**Door:** two-way
**Blast radius:** darn
