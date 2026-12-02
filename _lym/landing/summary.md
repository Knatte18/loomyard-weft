# Keep each gate fixer episode's record and report it per run

A row gate fixer's start, end, outcome and the gate's verdict over its work now outlive the worktree, and a new `lym report fixers` verb tallies them.
Until now the fixer's records sat under the run's scratch directory and went with the worktree, so measuring fixer time, hand-backs and timeouts meant reading Claude Code transcripts.

## What changes

- The row gate fixer records move from the run's scratch directory to `_lym/kept/gatefix/<row>-<history>-<repeats>/`.
  The landing index row counts that directory among the kept records, so the run's archive tag holds it.
  `shedrun.KeptGateFixerDirRel` and `lymdirs.KeptGateFixerDirName` name the path.
- `gatefixer.Record` gains two keys:
  - `endedAt`, the RFC 3339 time the wait found the fixer ended.
  - `verdict`, the gate's judgment over the fixer's finished tree: `passed`, `pending`, `handed-back` or `terminal`.
  Both are optional, so a reader that does not know them accepts the file.
  An earlier record, or a fixer replaced after an interruption, holds no verdict.
- `gatefixer.ParseRecords` and `gatefixer.VisitRow` decode a records file read from a git tree and read a row back out of a visit directory name.
  `gatefixer.VisitDirName` is now the one place that builds the name.
- The records lock now comes from `lock.TrackedFileLockPath`.
  For a file under a `_lym` directory that helper places the lock in the checkout's lock directory instead of beside the file, so a kept records file commits without it.
  No test pins that placement.
- `lym report fixers [--since <date>] [--format json|markdown]` reads every archive tag committed on or after the date.
  Per run and row it reports the episodes, how many replied, how many ended without a reply (timeouts and interruptions counted apart), how many the gate passed over and handed back, and the summed spawn-to-end time.
  A total over every run follows.
  A records file that does not decode, or a visit directory that names no row, is a finding, and the rest of the tag still counts.
- `reportengine`'s kept-record listing now descends to any depth, so `lym report landed` lists the new directory's files.
- The gate fixer stencils no longer forbid every path under `_lym`: they exempt the reply file the prompt names.

## Design decisions

- An interrupted fixer that the writer reworks stays live, so its end time is stored with `markEnded` when that happens.
  A later wait over the same strand keeps the stored time, as `markTerminal` does for any record that already holds one.
- A visit directory an earlier build left in the scratch directory stays in use for that visit.
  Its records name paths inside it, which a fixer that build left running still writes to.
  The archive does not keep such a directory.
- The records live in the archived run records, which are read from git objects like the other `lym report` verbs, and not in the machine-local gate run records.

## Check by hand

- `lym gate report` is not extended.
  Only `lym report fixers` shows fixer time, hand-backs and timeouts, because the machine-local gate run records hold no fixer episode.
  Confirm that is the intended reach.
- A fixer an earlier build left running in the scratch directory is not archived, so a run that crosses the upgrade loses that visit's records.
- Run `lym report fixers --since <date> --format markdown` on a hub that holds archive tags written after this change and compare against a known run's fixer episodes.
  No archive tag with the new directory existed to run it against.
- `TestGateFixerRecordsDir` pins the kept location, and the `reportengine` tests read it from a fake records repository.
  No test covers the landing index row's new kept-path candidate or the lock placement above, so check both.
- Check that the stencil change, which lets every gate fixer write its reply file under `_lym`, leaves no other path open.

## Merge danger

**Door:** one-way
**Blast radius:** report

The door is one-way because a kept `records.json` carrying `endedAt` and `verdict` lands in archive tags, which a revert of the landing commit does not rewrite.
The change reaches `loomcli`, `shedrun`, `lymdirs`, `reportcli`, `reportengine` and both gate fixer stencils, so a mistake would also break fixer spawning and `lym report landed`.
