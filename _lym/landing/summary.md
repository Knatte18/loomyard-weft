# Bench Weaver against Webster again on one landed plan

Adds a second comparison of the two implementers, at `docs/research/weaver/bench-2026-11-28/report.md`,
with both review reports under `reviews/` and an entry in `docs/research/README.md`.
Documentation only.

The first comparison had a single plan on which both implementers ran the same day.
This one was to repeat all three of its plans after the changes it asked of Weaver.
It ends after the first, `board-viewer-server`: one result is enough for now,
and a new comparison follows once Weaver and its batch profile are revised.
`launch-manifest-parity` and `gate-test-map-mode` were not run.

## What the report finds

| | Weaver | Webster |
|---|---|---|
| Wall time | 114m29s | 97m20s |
| Cost | $11.39 | $12.28 |
| Cards committed | 9/9 | 9/9 |
| Review findings (blocking) | 26 (2) | 22 (2) |

- Weaver's own attempt timeout, the deviations in its `summary.md` and its gate spans all show.
- Its saving comes from cache reads: Webster's forks carry the Master's context into every call,
  and Weaver gives 60% of that difference back through larger growth within its batch sessions.
- Weaver twice rewrote its whole cache after about five minutes without a call, for $1.16.
- It recommends keeping Webster as the default implementer and switching Weaver on per task.

## Limits

One plan, one run and one review per implementer.
The binary was rebuilt while Weaver's final verify ran.
The report's recommendation asks for the two remaining plans before the default changes; they are left to the new comparison.

## Merge danger

**Door:** two-way
**Blast radius:** docs
