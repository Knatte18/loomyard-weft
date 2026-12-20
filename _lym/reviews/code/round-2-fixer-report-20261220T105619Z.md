---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The sentence is in the DriverRecords.Session doc, with three changes to the proposed one. It sits after the two 'So they show' lines, not before them, where 'So' would follow from the gap. It excepts a tool call that makes tool calls of its own, because hooks fire inside a fork and touch the stamp (internal/shuttleengine/claudeengine/doc.go: 'A tool call, a fork's included, and a compaction move the run's activity stamp without growing the events file'). It names the session's run files, not all the records, because a long waiter call keeps the beat fresh."
---

## Changes

- `internal/battenshed/innerrun_haltquiet.go`, the doc of `DriverRecords.Session`: added "No hook writes while one tool call runs that makes no tool calls of its own.
  Such a call longer than shedverbs.DriverBeatStale lets the session's run files go stale until it ends."
- No test was added or changed, so no red check applies.

## Verification

- The first two F1 commits each passed `lym gate test --guards ./internal/battenshed`.
- The last F1 commit, a comment-only rewording, did not run through the gate (see Deferred).
  `go vet ./internal/battenshed`, `gofmt -l` and `lym loom lint-comments` pass on it.

## Self-check

- fix-code-correctness, MEDIUM (false for a fork or subagent call): fixed differently from the lens's example wording, merged with the fix-proposal LOW.
- fix-code-correctness, LOW ("the records" includes the beat): fixed, merged with the two MEDIUMs below.
- fix-code-consistency, MEDIUM ("the records" includes the beat): fixed, the sentence names the session's run files.
- fix-proposal, MEDIUM (false when the long call is the waiter): fixed differently, by naming the session's run files instead of excepting the waiter.
- fix-proposal, LOW (false for a fork or subagent call): fixed, the sentence excepts a call that makes tool calls of its own.

The consistency lens also noted, outside its scope, that the Design decisions of `_lym/landing/summary.md` say "one tool call longer than that" without the waiter exception.
The fork and subagent exception applies to that wording too.
I left the description unchanged.

## Disputed

None.

## Deferred

No finding is deferred.

The gate has not passed on the final commit.
The verify gate failed for this round with "the call's host is farm, and no listed peer can take tier1: the peer septim: no farm is connected to the farm listener" (`.lym/verify/verify-4.log`).
No finding in it concerns the code.

On the repair attempt, `lym gate test --guards ./internal/battenshed` ran the target package's tier0 tests on this machine after the farm run gave no result: 379 passed, 0 failed, 1 skipped.
Its later steps were refused for want of a farm, so vet and the guard tests have no result on the final commit.
`lym gate farm start` failed: "the farm machine does not answer over SSH at ssh://lymfarm@100.106.191.82:2222" with "Connection reset by peer".
The parent or operator must restore the farm machine (on, this machine approved as a peer, `lym peer start` run) and re-run the gate.
No code changed in the repair.

The orch then reported the farm connected again (creel #10603), and the verify gate failed a second time the same way (`.lym/verify/verify-5.log`).
A further `lym gate test --gate code-burler-fix` was refused for the same reason, with `lym gate status` showing no connected farm.
The parent was told and asked to reply once the farm is connected.

## Handed to the parent

None.

## Rulings

None reached me as a message.
The arbiter's ruling quoted in F1's `fix` is covered by F1's disposition, which narrows its wording.
