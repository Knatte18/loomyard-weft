# Archive each gate fixer's end, outcome and verdict; add report fixers

A row gate fixer's records, report and reply lived in the run's scratch directory, so they went with the worktree:
nothing durable said when a fixer ended, whether it replied, timed out or was interrupted,
or whether the gate passed over its tree or handed the failure back to the writer.
Measuring the fixers meant reading session transcripts.

## What changes

- **Records move into the kept directory.**
  The row visit directories now live under `_lym/kept/gatefix/` (`lymdirs.KeptGateFixerDirName`, `shedrun.KeptGateFixerDirRel`) instead of the scratch directory.
  The status commit stages the kept directory and the archive tag keeps it,
  so every records file, report and reply survives the worktree.
  The row store's lock moves out of the tracked tree through `lock.TrackedFileLockPath`, so no lock file is committed.
  The index row's kept records list the new subdirectory.
- **A terminal record keeps its end and the verdict over it.**
  `gatefixer.Record` gains `endedAt`, the time the wait found the fixer ended (`Result.EndedAt`),
  and `verdict`, the judgment of the gate run over the fixer's finished tree:
  `passed`, `pending`, `handed-back` or `terminal`.
  A fixer replaced after an interruption keeps no verdict;
  a fixer whose wait failed before its end was read keeps no end time.
- **`lym report fixers [--since <date>] [--format json|markdown]`** reads those records from every archive tag in the window.
  Per run and row it counts the episodes, done and dead fixers, timeouts and interruptions, fixers still running at the tag,
  the gate's passes and hand-backs, and the summed spawn-to-end time; a total over the window follows.
  `gatefixer.ParseRecords` decodes a records file read from git, and `gatefixer.VisitRow` reads a visit directory's row back from the name `gatefixer.VisitDirName` makes.
  An undecodable records file or a directory that names no row visit is a finding.

## Design decisions

- **The archived run records, not the gate run records, hold the episodes.**
  Gate run records are machine-local, describe one tier run each, and are pruned after 14 days;
  a fixer episode spans a row visit and must be measurable over weeks.
  The kept directory is already the home of the landing fixer reports, and it reaches the archive with no new writer.
  `lym gate report` is therefore not extended: it reads only the machine-local tier run records,
  and the per-run and over-a-period figures come from `lym report fixers` instead.
- **The existing records file is the durable record.**
  Moving the visit directories into the kept directory keeps one writer, the row store,
  rather than copying each episode into a second record at its end.
- **A hand-back is the gate's verdict, not the fixer's status.**
  A fixer can reply and still leave the gate failing, and a dead fixer can leave it passing,
  so the record keeps both and the report counts them apart.
- Episodes recorded before this change have no `endedAt` or `verdict`; the report counts them but adds no time or verdict for them.

## Merge danger

**Door:** one-way
**Blast radius:** gatefixer
