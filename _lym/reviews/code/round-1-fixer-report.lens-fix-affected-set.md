```yaml
lens: fix-affected-set
outcome: reported
```

**Lens fix-affected-set: no findings.** I reran the set searches behind F1, F5 and F3 in one call. F2 and F4 have no set premise, so I left them unchecked.

- **F1:** `HeadOnOrigin` was the only site the review named, and the fix covers it. The search also finds six other `"refs/remotes/"+originRemoteName+...` literals, at `addadopt.go:54`, `pushclassified.go:725`, `clone.go:315`, `clone.go:831`, `checkout.go:129` and `boardweft.go:32`. Those are pre-existing code the diff doesn't touch, so under the rubric they are out of scope.
- **F5:** both named comments were fixed. The remaining mentions of the record's lifecycle already agree with the new wording: `doc.go:140`, `verifygate.go:159` and `finalize_batch.go:245`. `docs/research/rewrite/shrink-estimate-2026-11-18/landingshed-spec.md:41` still says "a pass removes it". It is a dated research snapshot, so I left it alone.
- **F3:** `deployLogFileSuffix` is used only at `land.go:320`, and the retry path is the only added consumer. No other code or doc names the deploy log path.

Calls made:
1. One `grep` over `internal/fabricengine` for `"refs/remotes/`, `internal/landingshed` and `docs` for the failure-record lifecycle comments, and `internal` and `docs` for the deploy log suffix. My context had only the review's named sites, not the full sets.

I created no throwaway repositories.
