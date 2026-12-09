```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun F1's search for fast-forward claims about a beam only behind its parent, and check the fix covers every site.

- **Review sites:** `internal/beamcli/doc.go`, `internal/beamcli/mergeparent.go`, `internal/beamcli/cli.go` and `_lym/landing/summary.md` lines 12 and 22 are all fixed.
- **First search:** case-insensitive `fast-forward` or `ff`, filtered to beam, merge-in or merge-parent lines, over `internal/beamcli`, `docs` and `_lym/landing`. It left no stale claim. The one `_lym/landing/summary.md:20` hit says the verb itself does not fast-forward the beam branch, which is accurate.
- **Second search:** repo-wide, `fast-forward` filtered to merge-in, merge-parent or only-behind, excluding `_lym/reviews`. Its hits are all unrelated:
  - `internal/fabriclayout/origintypes.go:312` is a refusal constant.
  - `internal/landingshed/finalize_test.go:1197` and `internal/landingshed/finalize_integration_test.go:365` concern a separate `fastForward` task kind.
  - `internal/landingshed/landingrecord.go:36` and `internal/fabriccore/boltpull.go:73` are other contexts.

Throwaway repositories created: none.

Tool calls:
1. Ran a grep over `internal/beamcli`, `docs` and `_lym/landing` to rerun F1's search. My context held only the sites the review named.
2. Ran a repo-wide grep for the same claim in other files. The review's search covered only named sites.
