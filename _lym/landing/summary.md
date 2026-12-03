# Orch resume names the run directory of the session it resumes

A resume of the orch session named no run directory, so the launch could not read the account the session had run under.
Naming it is not enough on its own:
`Runner.start`'s opportunistic orphan sweep runs before the launch reads that directory, and could remove it once its strand was gone.

The orch now records the run directory of each launch and names it when it resumes the session, so the resumed session stays on that account.
The sweep keeps the directory a resume names.

## Design decisions

- `orchengine.State` gains `run_dir`, written at every start launch and passed as `Spec.ResumeRunDir` on resume.
  It is optional on read: a state file from an older binary decodes with it empty, and that resume names no directory.
- Binding a live strand that start did not launch clears `run_dir` along with the session id, since both named another run.
- `sweepOrphans` takes a directory to keep whatever its record says; an empty value keeps none.
  `Runner.start` passes `spec.ResumeRunDir`, so this applies to every shuttle resume that sets it, not only the orch's.

## To check

- Only the resuming start's own sweep keeps the orch's recorded run directory (`internal/shuttleengine/rundir.go`, `sweepOrphans`).
  Another start's sweep in the same worktree may remove it first,
  for example after `lym orch stop` removes the orch strand while its run record still reads running,
  once the directory passes the age guard.
  The resume then does not find the recorded account, as before this change.
  This path was read from the code and not reproduced;
  decide whether the gap is acceptable or the directory needs a keep that lasts until the resume.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
