```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. No findings.

- **F1:** The two sites the review named, the study's preamble and the index entry, are both updated. The remaining `status: open` and `nothing has yet acted on the study` hits are other studies, or the README's own preamble and template text. None of them concerns this study.
- **F2:** The trial row at line 305 now reads `0.73 times the landing` for the original. The trial cell still reads `8,192 stated (1.07)` and not `(1.07 times the landing)` as the review asked. This is a minor wording gap against the review's proposed fix, which I judge below the rubric's LOW bar, since the direction now matches. Row 292 already uses `1.25 times the landing`. No other ratio cells remain.
- **F3:** The only references to the moved file are `docs/research/README.md:333` and the study's own preamble and text. The README link is updated to `raddle/raddle-stencil-tune.md`, and the study now cites `raddle-split-quality.md` bare. The README link for the earlier study (line 331) is unchanged and still correct. `_lym/landing/summary.md:55` now matches the file's location, `docs/research/raddle/`.

Throwaway repositories created: none.

Tool calls:
1. One Bash grep over the repository for all three findings' sets, because my context did not show the other references, the ratio cells or the other `status: open` sites.
