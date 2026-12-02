```yaml
lens: fix-affected-set
outcome: reported
```

No findings. Both remaining twins are already covered.

Task: lens fix-affected-set. I reran the search behind each finding whose premise is a set (F1, F6, F7) and checked that the fix covers every member.

- **F6** (the unjudged-kinds enumerations): the fix changed every enumeration the review listed, plus `prreview.go:723`, which the review missed. The only enumeration left unchanged is `internal/landingshed/doc.go:119`, which lists only a runner crash and a memory pressure stop. The lines right after it (120-122) cover the config refusal and its rerun, so the doc is not wrong. The hits in `gateslot/doc.go:177`, `gateslot/runlog.go:2` and `gatecli/run.go:304` describe printed lines, not the unjudged set, so they are out of scope. Note: `doc.go:119` is the only enumeration the fix left as it was, if you want it widened for consistency (LOW at most).
- **F1** (the stamp-naming prose): a search for build stamp, `BuildStampPath` and `build-stamp` beside newer, skew or refusal finds only `newerbuild.go:15-20`, which describes `BuildStampPath` itself and is correctly kept because `hubreconcile` still uses it. No doc, pattern entry or comment still says the refusal class reads the build stamp.
- **F7** (the build-skew explanation): `internal/loomcli/halt.go:108-109`, `internal/loomcli/doc.go:13-15` and `internal/loomengine/anomaly.go:33` already cover a config the run's lym read. `docs/research/autonomy/stop-classes-2026-11-27.md:63` is a dated research table, a measurement report that stays as recorded.

Findings left unchecked: F2 (a test gap), F3, F4, F5 and F8 (single-site changes, not set premises).

Throwaway repositories created: none.

Tool calls:
1. A three-part grep for the F6, F1 and F7 sets, because my context held only the reviewer's partial lists.
2. A read of five spans in `halt.go`, `loomcli/doc.go`, `anomaly.go`, `landingshed/doc.go` and `gateslot/doc.go`, to judge the remaining hits from call 1.
