# Leave out darn prompt passages that cannot apply to the run

The darn writer's prompt carried every rule on tests and measurements in every run, also where none of them could apply.
It now leaves out three passages when the run's config, its entry's labels and the hub's test tiers rule their case out.
A passage they cannot rule out stays, and its wording is unchanged.

| Passage | Left out when |
|---|---|
| Rule on gate measurement calls | the run writes no report, each type label of the entry is `bug`, `enhancement` or `feature`, and it has no `gate` label |
| `## Test economy` and `## Loosened checks` | the run is a dossier run, or it has `darn.report_dir` set and `research` is the entry's only type label |
| Lines on a .NET project that ran no test | no tier of the hub uses the `vstest` counter |

Word counts of the whole prompt, for this hub's rules and a writer whose verify gate has a fixer:

| Run | Before | After |
|---|---|---|
| Study, profile `research` | 7,820 | 7,220 |
| Ordinary Go change | 7,126 | 6,624 |
| Bug | 7,574 | 7,072 |

The counts were not taken from three rendered prompts.
They start from one rendered prompt of a Go change, corrected for the stencils that differed from this branch's base,
and add or subtract the word count of each passage.

## Design decisions

- **A study keeps the measurement rule.** The `research` type covers measurements as well as studies, so its label cannot rule them out.
  The same holds for every run that writes a report, whatever its labels.
- **Unknown means keep.** The measurement rule also stays when the entry has no labels, has a type the hub added,
  or stands on a board with no `research` type.
  The .NET lines stay when an ungated writer's hub has no `gate.yaml`.
- **The labels are trusted.** An entry labelled only as a change, with no `gate` label, that still asks for gate measurements gets no measurement rule.
  Likewise, a study whose scope later grows to a code change gets no test rules; Code-Review still judges its tests by them.
- **The .NET lines follow the tiers, not the language row.** The report line they explain is printed only for a `vstest` tier, which a hub of any row may declare.
  That fact moved from `internal/gatecli` to the counter's declaration in `internal/langtable`, so the gate and the prompt read the same one.
- **An unloadable `gate.yaml` now also fails the prompt of an ungated writer.** Before, only a gated writer's prompt read the file.
- The pre-run stencil check reads all the conditional passages, so a missing one is still refused before the run needs it.

The study that proposed this, `docs/research/cherny-workflow-study.md`, stays open for its bench of a shorter prompt.

## To check by hand

- No test was run while writing this change; the packages were built and vetted.
- No test covers the step that hands the entry's labels and the label vocabulary from the board to the prompt.
  The rules themselves are covered by new rows in `TestDarnSpec`, and the `vstest` case by a row in `TestWire_RecipeSeams`.

## Merge danger

**Door:** two-way
**Blast radius:** darn
