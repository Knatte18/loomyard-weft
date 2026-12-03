```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1 and F2 doc fixes agree with their surroundings (lens fix-consistency).

- **LOW** | `internal/battencli/cli.go:175-176`, the sentence F2 added about a marker with no strand. Its twin at `internal/battencli/wire.go:1328` was left unchanged. It still says "ArbiterInFlight reads the task worktree's in-flight arbiter marker against the pair's reed directory." That seam returns `arbiterInFlightFrom`, which for an empty `StrandGUID` reports the marker alive without reading the directory (`internal/battencli/inflight.go:28-30`). This is the same incomplete summary F2 fixed in the package doc. Adding a line to `wire.go` would also move its ratchet entry (1790, per the review), while rewording the existing line would not.

I found no other disagreement. `battenshed/deps.go:119-120` and `inflight.go:15-16` match the new `cli.go` wording. The two replacement sentences in `shedarbiter/doc.go` match `writeMarker` and `removeMarker` in `call.go`.

I created no throwaway repositories.

Further tool calls:
1. Repo-wide grep for descriptions of the arbiter marker and hold, because my context held only the changed files and a few neighbours.
2. Grep with context on `wire.go`, `deps.go` and `loomengine/arbiter.go`, plus `git diff --stat`, because my context lacked those comment blocks.
