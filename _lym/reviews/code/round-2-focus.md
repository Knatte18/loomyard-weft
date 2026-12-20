---
round: 2
focus:
  - "internal/restorebytes/measure.go (runStage) and internal/machinecli/restorebytes.go (restoreRequest): is every TMPDIR handed to the stage child a run directory or a session directory, as the Temp root rule of PATTERN-lym-files requires, and does the stage write grant cover what it needs and no more?"
  - "internal/restorebytes/stage.go (RunStage): can the confined restore, which runs project-defined code, read any lym credential or any path the Credentials rule of PATTERN-tent-exits covers? Check the whole read and exec rule set, and what the package doc, the verb help and docs/benchmarks/cold-restore-bytes.md say it can reach."
  - "internal/restorebytes/measure.go (Measure): can the measured restore write, truncate or replace the events file the byte figure is summed from, through any directory the stage grants write on?"
  - "internal/restorebytes/doc.go and docs/benchmarks/cold-restore-bytes.md: do their claims about what is counted and what the figures rest on (UDP and DNS, the one-node C# restore against multi-node restores recorded in docs/tenter-network.md, the home the restore saw, the proposal table) match the code and a measurement that exists?"
---
