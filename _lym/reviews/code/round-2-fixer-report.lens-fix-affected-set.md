```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

All three sites the review named now say "cut from 36 to 23" or "cut 36 to 23": the summary title, `docs/research/README.md:453` and the preamble of `report.md`. A grep for `halved` and half-style wording across `docs`, `_lym/landing` and `internal/hubreconcile` found nothing else about hubreconcile's walks. The other hits are unrelated: `fabricengine`, a pair-add measurement, and a 2026-11-16 survey sentence about where tier1 seconds sit.

The summary's body lines, including the measurements table, were not part of this search.

Calls made:
1. One `grep` for `halved` or `half` near hubreconcile, tier1 or walk across `docs`, `_lym/landing` and `internal/hubreconcile`. My context held only the three edits, not the rest of the tree.
2. One `grep` for the old figures (`36 to 23`, `a3876199d`, the old `Ensure` counts) across the same paths, to see whether any stale figure survived outside the edited sites.

I created no throwaway repositories.
