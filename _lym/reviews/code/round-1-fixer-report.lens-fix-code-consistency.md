```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F2/F3 fix.

Sets left unchecked: none. F2's and F3's claim sites were searched again; F1 is held by the parent and was not fixed.

1. **LOW: F2's twin in the change description was left as it was.**
   - **Changed text:** the reworded F2 claims in `internal/shedverbs/doc.go`, `internal/shedrun/paths.go`, `internal/battenshed/doc.go` and `internal/battenshed/innerrun_haltquiet.go`.
   - **What is wrong:** `_lym/landing/summary.md:12` still says "The waiter runs inside the driver's session, so a fresh beat shows that session alive". That is the claim F2 corrected, false for a tented driver, whose waiter the strand broker runs.
   - **Related line:** `_lym/landing/summary.md:22`, "A newer beat shows a strand that came up after the finding", is the twin of the `strandSeenSinceNone` comment the fix reworded to "a waiter ran".
   - **If edited:** run `lym loom validate-description` afterwards.

2. **LOW: two comments name `DriverBeatStale` in packages that don't declare it.**
   - **Changed text:** `internal/dobbyengine/passes.go:75` (`RunView.ChildDriving`) and `internal/battencli/dobbyreads.go:534` (`childDriving`): "The beat is live only while a loop waiter runs and for DriverBeatStale after it."
   - **What is wrong:** the constant is `shedverbs.DriverBeatStale` (`internal/shedverbs/loopwait.go:39`), so the bare name resolves to nothing in either package. A reader of `dobbyengine` cannot tell what it is.
   - **Same pattern:** `internal/battenshed/doc.go:72` and `innerrun_haltquiet.go:20,25` also use the bare name, though that package imports `shedverbs`.

Tool calls:
- Grep for beat and loop-waiter claims across non-test source and docs: my context held only the parent's earlier, narrower pattern, taken before the edits.
- Grep of test comments and `_lym/landing/summary.md` for beat claims: my context had neither the summary text nor the test comments.
