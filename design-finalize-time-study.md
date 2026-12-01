# Study why Finalize took about 45 minutes a run on 2026-12-01

`finalize-time-study` · Task · research, gate, landing · starting · Worktree-Create

## Seen (2026-12-01)

`lym report timing --since 2026-11-28 --format markdown` gives darn's `publish-finalize` phase a median of 10m45s over the window,
but on 2026-12-01 the phase took 15h42m summed over 21 runs, about 45 minutes a run, more than write or review.
Neve has two gate slots (`docs/research/speed/gate-slot-count-2026-11-30/report.md` found two the best count), the farm is down,
and `gate.memory_quit_mb` was raised from 4096 to 6144 the same day after memory guard kills in `internal/gatecli`.

## What to do

A study, run as darn with profile `docs`, that lands one report under `docs/research/speed/`.
Split the `Finalize` time of the runs that landed on 2026-11-30 and 2026-12-01 into its parts:
gate slot wait, each tier's own run, memory guard kills and their reruns, gate-fixer rounds, landing queue and parent lock waits, and the merge and push.
Name which part grew against the window's median, and rank the ways to cut it.

Bounds on runs:
- No `lym gate test` and no other test run: the study reads only run records, gate run records, drive reports, `lym report timing` and the systemd journal.
- At most two `lym report timing` calls.
- No code change; any fix it finds is named in the report for the orch to file as a note.
