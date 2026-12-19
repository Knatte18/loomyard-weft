# Cut the memory idle lym processes hold per run

`lym-idle-process-memory` · Task · bug, loom, shed, dobby · draft

## Problem

On 2026-12-19 lym held about 10 GB on Neve with 11-12 runs, 130-160 processes, and the user slice sat at its memory limit all afternoon.
A sample at 18:50 with most runs held: 85 lym processes, 3.1 GB anonymous memory (PSS).
33 of them are `lym loom step`, three per run (two plain, one `--until-stop --loop-keeper`), at about 55 MB anonymous each, 1.85 GB in all.
`loom drive`, `loom checklist` and `creel hook-wait` add one each per run at 50-60 MB RSS.
A process that only waits for a child or a file should hold a few MB.

## Scope

1. Take a heap profile of a waiting `lym loom step` and of a `loom checklist` and find what they keep live,
   such as loaded config, stencils, board state or parsed records.
2. Release that before the wait, or stop keeping a process alive that only waits, so an idle process holds a few MB.
3. Measure the anonymous memory of the lym processes of one run before and after, and state both in the change description.
