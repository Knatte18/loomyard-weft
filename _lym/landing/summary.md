# Research: fabric's engine redesign, before and after figures

Adds `docs/research/speed/fabric-engine-redesign-2026-12.md`, which measures the redesign of `internal/fabricengine`
against the targets set for it.
It also adds the report to `docs/research/README.md` and updates the outcome line of
`fabric-core-remeasure-2026-12-01`, whose engine time had not been measured again.

Production lines and the test and builder counts are compared from `0e4f21e36`,
time and git processes from `42172d7c2`, both against `dd91b43a0`.

| Figure | Before | Landed | Target | Verdict |
|---|---|---|---|---|
| Fabric production lines, with the git client packages' net growth | 54,685 | 54,794 | about 44,000 | missed |
| Engine production lines | 34,584 | 31,313 | about 22,000 | missed |
| Engine top-level tests | 466 | 24 | at most 60 | met |
| Engine fixture builder calls | 2,001 | 64 | at most 400, cap set to the total | met |
| Engine integration test package time, median of three | 6.0 s | 9.4 s | at most 40 s | met |
| Git processes of any one verb call | per call in the report | no call higher | no call higher | met |
| Git processes, sum over the 91 verb calls both sides make | 1,055 | 1,024 | at least 40 percent lower | missed |
| Git processes, pull's fast-forward case | 9 | 9 | at most 10 | met |

The report also lists every shared verb call, the fetches per side of pull and push, and the load beside each run.
No code changes.

## Design decisions

- The time and process figures start at `42172d7c2`, where the broad tests replaced the narrow ones.
  The time target was therefore already met on the before side,
  and the 155.3 s read earlier at `67f6a9c60` is not compared, being from another session and test set.
- Each side ran its own broad tests.
  The landed side adds cases, so the sum and the per-call comparison cover the calls both sides make;
  the five landed-only calls are listed apart.
- The time medians are of runs on one machine.
  Two earlier runs that went to another host are reported beside them.
- The pull fast-forward case starts the same number of processes as the target's list allows, but not the same ones:
  each side of the pair fetches twice.

## Merge danger

**Door:** two-way
**Blast radius:** docs
