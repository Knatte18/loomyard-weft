```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of this round's change set.

**Unchecked findings:** none. I checked these sets:
- F1: pause refusal routes in `start`/`resume`
- F2: readers of the `refusal` status field
- F4/F5: consumers of the stored hand-back
- F6: status writes that clear `refusal`
- F7: places that list the `start`/`resume` refusal kinds

F3 does not rest on a set.

**Findings**

1. **LOW.** Changed text: the F7 sentence in `docs/overview.md` and the "kind "paused"" help text in `start.go`/`resume.go` (also F1's new resume-line route).
   - The `internal/loomcli` package doc, a twin of those lists, was left unchanged and never names the `paused` kind.
   - `internal/loomcli/doc.go:97-110` lists the start and resume refusal kinds `owned_elsewhere`, `merge_in_progress`, `driver_busy` and `driver_not_parked`. Line 106 mentions the pause check only as a repeated check, with no kind.
   - `internal/loomcli/doc.go:131` reads "halted with a live parked driver: resumed, or refused with `merge_in_progress` or `driver_busy`". Since the F1 change, a pane send that a pause refuses on this path also returns `paused` (`resume.go:193-196`).
   - `docs/overview.md` points readers to this package documentation ("The `internal/loomcli` package documentation covers this").

The other sets are covered:
- **F1:** the only routes are `refuseRestart` and the two `resumeParkedDriver` callers, and all of them now carry the kind.
- **F2:** `dobbyreads.go:248` is the only reader of the field.
- **F4/F5:** only `pauselift.go` consumes `PauseEpisode.HandBack`.
- **F6:** the writes that clear the field are the two in `goto.go`, the one in `failedstop.go` and the marked persist in `run.go`, and all are now tested.

**Tool calls**
1. Grep for writes of `Refusal`, `Transient` and `State`: my context lacked a repository-wide list of status writers.
2. Grep for pause refusal and send sites in the `loomcli`, `shedverbs` and `batten` packages: my context had only an earlier, narrower search.
3. Grep for refusal-kind names in docs and for pause-coverage text: my context had not searched the docs for kind lists.
4. Grep of package docs for kind names and of `HandBack` consumers: neither had been searched.
5. Read of `internal/loomcli/doc.go` lines 85-139: my context lacked the text around the grep hits.
