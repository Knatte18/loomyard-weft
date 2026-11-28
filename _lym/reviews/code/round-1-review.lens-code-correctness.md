```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's added and changed functions and error paths.

**List: function or branch, case run, result**

Push of one side (`pushside.go`, `pushclassified.go`, `executor.go`):
- `readSide`, branch unreadable: one push, raw error returned. Correct.
- Records or code side, namespace read fails: `other` record before origin is read. Correct.
- Same side, upstream is none, pruned, tracked or another error: matches base. Correct.
- Bolt, each unseeded-board read failing (origin head, fetch, tip, history, records branch): same text, failed read still reachable through `errors.Is`, no record. Correct.
- Bolt with nothing unpushed: record cleared. Correct.
- `judgePushOrigin`, gone branch with two delays, transport lookups, then success or gone, `SingleAttempt`: same rounds and verdicts. Correct.
- `checkOrigin`, non-transport lookup error, entry-judgment error, ended entry with a failing ref delete: matches base. Correct.
- Rewind check on prime, pruned ref, missing origin commit: matches base. Correct.
- Transport retry loop, exhausted push (its wrapped error is a remote refusal, not transport): matches base. Correct.
- `judgeRetry` over done, deferred, takeover, origin ahead, rejected, failed, auth, anchor stop, conflict, protected and protected-unrejected: same class, joins and errors. Correct, apart from finding 2 (log only).
- `judgeRejection` and `failRejection`, unmade commit, fetch, tip or compare failure, holds more or nothing lacking: correct.
- `errOf` index mapping with waits interleaved; `classifyFailure` cause for gone, rewound and transport lookup: correct.
- `outcomeClassOf` precedence against the old `rejectionRetryKind` and `classifyFailure`: correct.

Failed push, lock, pair push and local reads:
- `MergeFailedPush` on first and later failure; nil notifier and notifier error: correct.
- Way-forward delegations with an empty worktree, and weft or Bolt paths now also resolved (`NamedWorktree` needs no worktree): correct.
- `DescribePushLockHolder` on an absent, unreadable or empty record; `SidesProgressed`; `FlaggedLoopNext` on first acquire, re-acquire and step error: correct.
- `RecordsSideLanding` with push error, landed, deferred since start, lookup transport or other failure, on origin past the delays, gone; reader failure: correct.
- `RunCommitsAhead` and `TipsOnOrigin` with no commits, no upstream, pruned ref, held ceiling, ancestry error: correct.
- `coalescePushSides` and `PushPairAnchored` seam refusal: before any lock. Correct.

Seams and origin reads:
- Setters and their restore, `refuseUnsuppliedSeams`, installer, hubforge once: correct.
- `ReadOriginFor`, `MarkBeam`, `RemoteOnly` (`remoteBranchTips` never returns a nil map): correct.
- `OriginRunStatus`, `OriginCodeTip` with absent record or empty history: correct. Unparseable record: finding 1.

Reconcile:
- Pre-lock refusal per scope; transport retries ending unreachable; non-transport and fetch errors; lock failure halfway and release order: correct.
- `judgeBranch` and `JudgeBranch` per state; `branchStopWayForward` on non-stopping states and blank marker: correct.
- `ClassifyEntries` and the ended-entry merge and filter: correct.
- `EndedTeardowns` with busy, error, no seam, judge-only, own run: correct. A later slug's read failure now aborts before any teardown, which card 10 licenses by making these pre-lock reads.
- `runRecorded` with an absent file or a bad record: correct (text change licensed).
- `moveAll`, `movePrime` (run scope still never reaches the lock), `move` probe, move-record and anchor order, `reconcileRecordsBranch` per result: correct.
- `clearStalePushFailures` with a missing path or a read error: correct.

**Findings**

1. LOW, design. `internal/fabricengine/handover.go` (`originStatusAtTip`) and `internal/pairteardown/runread.go` (`childOnOrigin`).
   - A status record that does not parse no longer names the file in its error.
   - The base said `parse <statusPath> at <tip> in <root>`. It now says `parse the status record of <slug> at <tip> in <root>`, and on the pairteardown path only `parse the child run record of <slug> on origin`, with no path, tip or repository.
   - So an operator is not told which file to repair, and D5 asks for the same printed errors.
   - Evidence: the removed lines of `originStatusAtTip` in `originreads.go` (diff piece for fabricengine part 3); `handover.go:219-228`; `pairteardown/runread.go:129-140`.

2. NIT, design. `internal/fabricengine/pushclassified.go`, `pushJob.sleep`.
   - The two distinct warnings, "push failed in transit, retrying" and "rejected push retried", are now one "push failed, retrying" with no `attempt` field.
   - The trace log no longer says which retry loop ran or how far it got.
   - Evidence: base `pushclassified.go` `retryTransportPush` and `settleRejection` against `pushJob.sleep`.

Outside this lens: `fabriccore/pushside.go` spells `--discard-work` as a literal where the base used `DiscardWorkFlag`.

**Tool calls**
1. Bash: `lymVerbDir`, `RemoteOnlyCommits`, `ErrPushRetriesExhausted` sites, `BranchState.Stops`. These bodies were not in the manifest.
2. Bash: `NamedWorktree` and `remoteBranchTips`. Callees one hop beyond the changed helpers.
3. Bash: push retry wrapping, `mapPlainPushError`, `IsTransportFailure`. Needed to judge how errors are classed.
