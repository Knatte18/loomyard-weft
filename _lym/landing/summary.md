# Report a Python hub's task run on Septim's farm

Adds `docs/research/pyt-septim-farm-trial.md` and its entry in `docs/research/README.md`, under the gate studies.

The report records the first trial of a Python hub's gate calls on the real farm on Septim.
The `pyt` hub ran one task on its `tally` package, and every gate call went to the farm:
darn-write, code-burler-fix, finalize and the `tiers 0 targets` call each ran one tier run on Septim, and none ran on Neve.
The task landed on `pyt`'s `main` as `03df02b` with no fault.
No run was abandoned or ended without a verdict, and no toolchain crashed.
The listener sent the farm Python 3.12.16 and uv 0.13.9.

## Design decisions

- The request asked for gate calls at tiers 1 and 2, but `pyt` declares neither, so every call was tier0.
  The report states this gap.
- The pytest counts the farm read back were not recovered:
  the gate report gives only run counts and times, and the task's worktree holding the traces was torn down at landing.
  The report records them as not recovered, rather than inferring them.
- The commit of the `lym` binary that ran the hub is not in the sources, so the preamble's `commit` is `unknown`.
- The one gap the trial met came at pairing, before the run: pairing succeeds when the hub's prime has no `.venv`,
  and the tier runs then stay local with no word why.
  It is filed as its own task, `farm-pair-venv-warning`, and the report names it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
