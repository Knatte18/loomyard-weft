# Add the groundwork profile, whose report becomes a dossier on the board

A study that answers whether something can and should be built had to commit its report to the code repository.
The new darn-only profile `groundwork` runs such a study without landing anything.
When the run is done, its board entry is a note of the new built-in type `dossier`, handle letter D, whose body is the whole report.

What changes:

- **Board.** `dossier` is a built-in note type that only lym writes, through `Board.MakeDossier`.
  A dossier never runs, and a write that makes it a task or a project is refused.
  The README gives dossiers a section of their own after the Sketches.
- **Run.** The new key `darn.dossier`, off by default, has the writer write its report to `_lym/landing/dossier.md` and commit nothing.
  A new row without an agent, `Dossier-File`, then makes that report the entry's body.
  `PR-Review` and `Finalize` are skipped for such a run, and `Dossier-File` is skipped for every other darn run.
- **Report.** It states whether the idea can be built and what that rests on, what the work needs, the largest risks,
  and whether the idea suits a goal project.
  The instructions on how to run a study are now one fragment that `research`, `driver` and `groundwork` share.
- **Notice.** The orch gets one line that the run left its entry a dossier, whatever `beam.land_notice` reads, as for a Sketch.
- **Triage and tidying.** Triage, its sweep lines and the autonomy module's removal of finished notes leave a dossier alone.
- **Rules.** `lym board entry-types` holds the line between `research` and `groundwork`, with `research` when in doubt,
  and what the operator's yes or no leads to.

Design decisions:

- `Dossier-File` halts the run when the report is missing or blank, when the task branch changes any path, or when the board refuses the write.
  The report stays in the run's records, and running the row again with the same report writes nothing.
- The profile turns Code-Review off, since there is no diff to review and the operator judges the report.
- With both `darn.dossier` and `darn.report_dir` set, `darn.dossier` wins.
- A task that depends on a groundwork task keeps waiting until the dossier is closed or removed, as with a Sketch.
- A groundwork run's writer may make bench pairs on the real hub, as a research run's writer may.

A hub whose own `board.yaml` lists a type starting with `d` has a clash with the handle letter D, and its config is refused until that type is renamed.
Check the hubs for one, such as `docs`, before the new binary reaches them.

New tests: `TestDossierFile_FilesTheWholeReportOrHaltsWithItKept` in the new `internal/loomshed/dossierfile_test.go`,
since no test of that package covered the new row, and a mistake there loses a study's report.
The other cases are rows and assertions in existing tests.
The test helper `dossierPair` is new in `internal/boardcli/verbs_test.go`.

Not run: a whole `groundwork` run on a real hub.
Try one to see that the writer follows the new prompt passage and that the notice reaches the orch.

## Merge danger

**Door:** one-way
**Blast radius:** board
