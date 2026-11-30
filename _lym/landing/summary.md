# Research: why darn runs took longer from 2026-W44 to W48

Adds `docs/research/darn-slowdown-study.md` and its line in `docs/research/README.md`.
No code changes, and no test, trial or bench was run for the study; it reads records already on disk.

The median landed darn run went from 29 to 64 minutes.
Neither the profile mix nor the diff size explains it.
Over runs of at most 3 hours, the mean rose from 32.6 to 68.4 minutes, and the largest causes are:

- the verify gates of `Darn-Write` and `Code-Burler-Fix`: 5.8 to 20.0 minutes per run;
- `Finalize`: 6.9 to 13.9, mostly its full test gate in W48;
- `Code-Burler-Fix` outside its verify gate: 6.1 minutes more;
- `Code-Burler-Review`: 1.8 to 7.8, with the step in W46 to W47 following its move to Opus.

From W47 to W48, where gate run records split the time, waiting for a gate slot went from 0.7 to 8.3 minutes
and tests running from 14.4 to 25.8, while the rest of a run went from 31.7 to 32.2.
The slot waits start on 11-28, when the hub's slot count dropped to 2.
Tests run slower beside other gate runs, which became more common.

## Design decisions

- The machine load comes from the system's `sysstat` samples, since the hub's own records hold no load figure.
  They start on 11-21.
- The report says what cannot be read: slot waiting before 11-16, parent lock waits before 11-27 and agent turn counts.
- Two runs are left out because `lym report timing` opens their span days after their rows ran.
  The report names them; the verb itself is unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** docs
