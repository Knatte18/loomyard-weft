```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that each finding's fix covers every member of its set (merge-in mentions, value-list literals, review-ending verbs, MergeTask marks, `land(` callers).

Unchecked list: F2 (decision-class, not fixed). F9, F10, F11, F14 and F7 are not set-premised, so I didn't search them.

**Findings**

1. **LOW** — `internal/dobbyengine/reinterpret.go#RenameRunSettingsValues` (F4's new merge-in drop).
   - The drop covers the board entries' `run_settings` only.
   - The hub's run profiles also hold beam settings per `<profile>.<recipe>`, and `renameProfileValues` rewrites them for the renamed values, as its doc comment says.
   - A `merge-in` there is neither renamed nor dropped.
   - It would be refused by the same per-task value check, if a profile can carry that value. That is unverified.
   - Evidence: `renameProfileValues` takes only `renamedModes()` and `renamedAutonomyLevels()`, neither of which maps `merge-in`.

2. **LOW** — `internal/landingshed/prreview.go:38`, `internal/landingshed/prreview.go:131` and `internal/landingshed/finalize.go:297` (F8's sibling set).
   - These say a `MergeAtOnce` landing merges "with no review".
   - Under review a beam is also `MergeAtOnce`, and a review wait now precedes its landing.
   - F8 fixed only the three sites the review named: `pullrequestmode.go`, `doc.go` and `overview.md`.
   - The same stale claim stands at `landingshed/finalize_pr.go:35` and `landingshed/finalize_pr.go:458`.
   - `landingshed/pullrequestmode.go:33` and `beamsetting.go:75` are accurate for `trail`.

**Covered sets, no gap found**
- **Template and docs (F5):** no `*.yaml`, `*.md` or `*.tmpl` file outside `fabric merge-in` prose still offers `merge-in` as a `pull_request` value.
- **Value-list literals (F13):** no other non-test list of `review|off|trail`. The one other hit is the test-only string in `boardengine/store_test.go:94`.
- **`MergeTask` (F12):** the only producer of the mark now is `hubgeom/tasksetting.go:74`. `parentOfChain` no longer sets it.
- **Review-ending verbs (F1):** the only doc naming the verb set is `PATTERN-landing.md:47`, which was updated. The orch-role and landing-template mentions concern `pr-continue` for task pull requests.
- **`land(` callers (F1):** the two production callers, `cli.go` and `dobbydeps.go`, were both updated and compile.

**Tool calls**
1. One `Bash` call ran five greps over the repository: `merge-in` mentions, value-list literals, `pr-continue` and review-ending rules, "no review" phrases, and `MergeTask`. My context held only the files the fixer read, not these site sets.

No throwaway repository was created.
