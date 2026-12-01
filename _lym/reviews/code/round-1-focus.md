---
round: 1
focus:
  - "Dead-function and field deletions in `internal/fabricengine` and `internal/fabriccore` (`FirstParentCommits`, `CodeTreeAt`, `IsPushRejected`, `TrailerCommitsOf`, `IntegrateOutcome.Replayed`/`.Skipped`, `TeardownOutcome.ArchiveSkipped`): does any production caller, `main` or other package still read them, and is `PushWeft`'s move to `export_test.go` the only use left?"
  - "The engine's Finalize now driven by `fabriccore.NextFinalizeRead` and `LiveEnded`: does the replaced narrowing of the ended set behave the same on every path, including empty, partly ended and error cases?"
  - "`removeWeftWorktree` after its remote branch is dropped: does every caller rely on that branch never being enabled, and does any teardown path lose a remote deletion it used to perform?"
  - "Merged helpers (first-error and last-error keepers, push lock, upstream state mapping, first-parent log parse, commit-range prologue, junction facts, sibling census, records-anchor reads, origin records tip): does each merged version keep the error precedence, ordering and edge-case handling of every copy it replaced?"
  - "Forwarders replaced by aliases or core types (`SetAsideCommit`, `ReplayOutcome`, `PullOutcome` vs `PullResult`, `remoteOutcome` vs `TeardownOutcome`, `cloneArgs`): do field names, zero values or serialized output that other code reads change?"
  - "Test edits against the `Loosened-Check:` trailers (`TestIntegrateWeft`, `TestTeardownResult`) and the other edited tests: is each removed assertion tied to deleted code, with no test of live behaviour weakened or dropped without a trailer?"
  - "Scope against the Sketch: the entry licenses behaviour-neutral cuts only; does any hunk change behaviour, add new code beyond the small core exports, or make the speculative engine redesign the Sketch excludes?"
  - "The change description's before and after fabric production and test line counts: do they exist, and do they match the diff and a fresh count?"
---

The decision record holds a board entry plus two parent entries.
They narrow the task to behaviour-neutral deletions and require before and after line counts in the change description.
The review range holds one cut commit and two comment-wrapping commits, so most of the risk sits in the cut commit.
