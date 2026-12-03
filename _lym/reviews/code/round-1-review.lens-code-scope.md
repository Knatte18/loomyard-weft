```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the board entry's goal points.

**Decisions.** The answer key is the decision record alone: the board entry under `## Goal`, with no `Added after Discussion` entries.
- **G1**: `arbiterInFlightFrom` treats a marker with no strand as alive until its deadline, so the batten notice waits for an arbiter that is still starting. This is the entry's Idea.
- **G2**: log a line whenever the arbiter's marker is written, removed or rewritten. This is the issue #377 suggested fix.
- **G3**: log a line when a shuttle start returns. This is also from the issue #377 suggested fix.

**Changes and what they trace to**
- **C1**: the strandless-alive branch in `internal/battencli/inflight.go:28-30`, the `Alive` doc line in `internal/battenshed/deps.go:120`, and the `StrandlessMarkerReadsAlive` row with its doc line in `internal/battencli/wire_test.go:189,232`. Traces to G1.
- **C2**: `arbiterInFlightFrom` and `readTacklerAsArbiterMarker` move from `wire.go` into the new `inflight.go`, and the ratchet entry drops from 1824 to 1790 in `cmd/lym/filelength_test.go:10`.
  - C1 forces this move. `wire.go` sat at its ratchet entry of 1824, so C1's added lines could not land there.
  - Moving the tackler reader alongside keeps both in-flight readers in one file. It shrinks `wire.go` and changes no behaviour.
  - Commit 7f82aff36 explains the move.
- **C3**: in `internal/shedarbiter/call.go`, the `writeMarker` and `removeMarker` wrappers now carry every marker write and removal:
  - written before the start;
  - written once the start returned, which is the rewrite with the strand;
  - written when the deadline is extended;
  - removed when the start failed, when the started strand was not recorded, and when the stop is settled.

  The `internal/shedarbiter/doc.go:22` sentence documents this. Traces to G2.
- **C4**: `RunnerShuttle.Start` logs each return, with the strand or the error, in `internal/sheddriver/agentshuttle.go:77-85`. Traces to G3. G3 names the shuttle start in general, so logging every shed-driven role is within it.
- **C5**: commits 0cda753a3 and 96b1a6169 re-break comment lines. They only touch lines the range itself adds, so C1–C4 force them.

**Each decision and the changes that build it**
- G1: C1, with C2 forced by it.
- G2: C3.
- G3: C4.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none. Everything I needed was already in the inherited context.
