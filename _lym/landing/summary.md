# Measure live waiting-process memory after the loop fold and cache bound

Adds the study `docs/research/wait-process-live-after-figures.md` and lists it in `docs/research/README.md` under platform.
The step-loop fold (`2cf93d863`) and the object-cache bound (`5b909d441`) were measured before only at a waiting command's start.
The study reads the anonymous memory (`/proc/<pid>/smaps_rollup`) of every live `lym` process on the installed `2cf93d863` build,
in two snapshots a few minutes apart, with each process's build revision and age,
and compares it with the table taken before the bound.

What it finds:

- The fold works: a run on the new build has `loom drive` and `loom checklist` at 10–11 MiB each beside its step child, with no keeper or loop.
  The processes that only wait fell from 41 MiB to 21 MiB per run.
- A waiting `loom step` still holds about 150 MiB, 87% of a folded run's 168 MiB.
  Steps built with the bound hold 149–168 MiB after 10 to 45 minutes, against 168–242 MiB before it, and their heap does not fall while they wait.
- The dobby (211–218 MiB, 264 MB before) and the board worktree's pusher (218–219 MiB, 299 MB before) grow back within two minutes of starting on the new build.
- The idle release does free memory where it is not live: one `gate test --wait` fell from 248 to 45 MiB, while a `gate test --gate card` holds 166–170 MiB as it waits on its detached run.

## Design decisions

- No process was restarted, and the study did not wait for processes to age:
  the snapshots read the machine as it ran, with ages named.
  At the second snapshot no process that works and then waits had run the new build for more than four minutes,
  so older processes built with the bound but not the fold stand in for longer ages, and the report marks them by build.
- Figures are in MiB from `smaps_rollup`'s kB; the before table states MB with no unit basis, a gap under 5%.

## To check by hand

- Long-lived figures on `2cf93d863`, over hours, are not measured.

## Merge danger

**Door:** two-way
**Blast radius:** docs
