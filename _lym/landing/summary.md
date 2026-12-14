# Add a study of whole-tree tier2 on the farm after the throttle came off

Adds `docs/research/farm-tier2-after-throttle.md` and its entry in the research index's gate section.
The study reads whole-tree `tier2` run records on Septim's farm in three sets, and changes no code or config:

| Set | Runs (passed) | Median wall | Median slot wait |
|---|---|---|---|
| Before, `-p=16`, 2026-12-11 | 122 (63) | 88 s | 1.2 s |
| Under the throttle, `-p=2` | 43 (32) | 203 s | 0.8 s |
| After, `-p=16` | 1 (1) | 87 s | 0.7 s |

Findings:

- `-p` explains the whole rise.
  With an empty farm queue at placement, the median was 203 s under `-p=2` against 84 s under `-p=16`,
  and the five throttled runs that shared Septim were no slower.
  Under `-p=16`, other runs on Septim added about 17 s of median wall.
- The one after run lies at the `-p=16` median and inside its 60–255 s range, so the farm is back where it was.
  Raising WSL2 to 16 processors left the farm's `-p` at 16, so no gain from the larger VM shows.
- Every placement record names `slots: 3` for the farm queue, under the one-slot throttle too.

## Design decisions

- The after set comes from other runs' landing checks, not from calls of this study's own.
  A run agent's whole-tree `tier2` call is refused before it starts, so the after set is the first three whole-tree Septim runs
  that started after the throttle came off at 2026-12-13T19:50:02Z and built with `-p` above 2,
  closed six hours after the study started.
  Only one such run came in before that limit, and the study reports with that one.
- Medians are over passed runs, since a failed or cut-off run stops early.

## Merge danger

**Door:** two-way
**Blast radius:** docs
