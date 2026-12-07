# lym reads /proc/<n>/cgroup millions of times, the creel daemon most

`proc-cgroup-reads` · Task · bug, creel · running · Code-Burler-Review

## What was seen (2026-12-07)

In one walk of a hub's life inside its closed area, lym read `/proc/<n>/cgroup` about 3.3 million times,
the creel daemon over half of them (`docs/research/area-outside-needs-survey.md`, data in
`docs/research/platform/area-outside-needs-survey/data/walk-1/`).

## Idea

Find which loop reads every process's cgroup, and read it once per process, or only on a change,
so the daemons stop spending CPU on it.
