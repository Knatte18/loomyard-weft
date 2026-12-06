```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. No findings.

Each finding whose premise is a set was searched again, and the fix covers every member:

- **F3 (245 packages):** `245\b` matches nothing in `report.md`, `docs/research/README.md` or `_lym/landing/summary.md`. No stale count is left.
- **F4 (12.0 s median):** the only places that state the median are `report.md:22` and `summary.md:13`, and both now say 11.8 s. `docs/research/README.md` has no such figure. The remaining "about 12 s per tier1 call" in `report.md` is the earlier study's rounded figure, which the review said to keep.
- **F2 (reordered sections):** the four in-document anchor links (`report.md` lines 34, 51, 335 and 375) all point at headings that still exist. The last two sections are `## Packages worth a fabricengine-style rewrite` and `## What in the gate's fixed cost could be cut`. No "section below" or "section above" wording is left. The index entry at `docs/research/README.md:450` names only content, so the move does not touch it.
- **F5 (tier2 medians):** `1.82` appears nowhere in `report.md` or `summary.md`, so the old median is gone from both.
- **F1 (loomcli's quickest run):** "quickest run was" appears nowhere in `report.md` or `summary.md`, so the old sentence is gone from both.

Calls made, no throwaway repository created:
1. One `grep` and heading listing over `report.md`, `docs/research/README.md` and `summary.md`, for the stale figures, the anchors, the headings and the index entry. My context held the pre-fix files, not the post-move heading and link positions.
2. One `grep` for `1.82` and `quickest run was` in `report.md` and `summary.md`, to confirm the F5 and F1 old text is gone.
