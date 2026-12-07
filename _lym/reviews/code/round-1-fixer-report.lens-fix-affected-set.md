```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the search behind each set-shaped finding.

Unchecked findings: none. F2 and F4 each concern a single site, so they have no set to rerun.

Covered:
- **F1:** `dobbyPiecerDeps` and the test's `wirePiecer` are the only `PiecerDeps{` constructions, and both set `KeepWarmCap`.
- **F3:** the stencil as read has no other unconditional instruction to run `nudge`.
- **F5:** the overview and `template.yaml` carry the wait. `doc.go` agrees with both. The comments on `config.go:163` and `beamsetting.go:71` describe only the run bound, which is still true, so I don't count them.

Findings:
- **LOW**, `internal/dobbyengine/piecer.go`, the `PiecerDeps` type comment beside the new `KeepWarmCap` field. The comment says "A nil Shuttle, Resolve or Level starts no piecer" and does not cover the new field. With those three set and `KeepWarmCap` nil, `offerPiecer`'s guard passes and `startPiecer` panics at `seams.KeepWarmCap()`. No current construction hits this, so only the stated nil contract is incomplete.

Tool calls (no throwaway repositories created):
1. Grep for `piecer_timeout_min` and `PiecerDeps` sites across the repository: my context held no repository-wide search for them.
2. Grep for piecer nudge and wait wording in docs, contracts, internal and patterns: my context held only partial greps of `doc.go`, `template.yaml` and the overview.
