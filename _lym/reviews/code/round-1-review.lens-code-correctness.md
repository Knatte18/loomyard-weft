```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I traced each function and branch the diff adds or changes through concrete inputs.

| Function / branch | Case run | Result |
|---|---|---|
| `Store.SetStatus` not-found | selector `"ghost"` on a board without it | Wraps `ErrTaskNotFound`; the message stays `task not found: ghost` and existing string asserts hold. Correct. |
| `Board.SetStatusPushed` → `writePushed` | mutate returns the wrapped not-found | `PullThenCommitWritten` returns `write.Write()`'s err raw (`fabricengine/bolt.go:214-216`), and so does the skip-git `CommitWritten` path, so `errors.Is` reaches `ErrTaskNotFound`. Correct. |
| `DoneWrite` seam | pruned entry; entry present; unreachable origin; `OpenHub` failure | Not-found → nil. Present → done and pushed. Unreachable → wraps `ErrOwnerOriginUnreachable` and stays owed. `OpenHub` err is returned. The only `ErrTaskNotFound` source is `Store.SetStatus`, and no other "task not found" site wraps the sentinel, so no unrelated error matches. Correct. |
| `settleOnOrigin` | empty ledger | `errors.Join()` of nil gives nil unsettled. Correct. |
| `settleOnOrigin` | landing A on origin with a failing DoneWrite, B not on origin | A goes to pending with run context and stays in the ledger; B is skipped. Returns (joined, nil). Correct. |
| `settleOnOrigin` | RunOwner fails | Appended to pending unwrapped, as at the base. Correct. |
| `settleOnOrigin` | `OriginHolds`/`HoldPair`/`updateEntry`/`WakePair` failure | Returns (nil, err): a hard error, not owed, same as at the base. Correct. |
| `dropLandedElsewhere` | unsettled A whose tip origin holds | Skipped before `WorkUnderOtherCommit`, so it is not dropped while its done write is owed. Correct. |
| `dropLandedElsewhere` | `OriginHolds` error | Returned raw, consistent with its other git reads. Correct. |
| `settleLandings` | Fetch fails | `owed(err)`. Correct. |
| `settleLandings` | unsettled plus a payOwedSteps hold | Returns both. Correct. |
| `pushParent` loop | on-origin A, carried B | A skipped, B allowed and pushed. Correct. |
| `pushParent` loop | tip neither on origin nor carried | Held as removed from the parent, matching the folded `removedFromParent`. Correct. |
| `pushParent` loop | every landing on origin | `allowed == ""`, no push. Correct. |
| `pushParent` loop | on-origin tip that carries a blocker | Skipping drops no needed hold, since a blocker carried by an origin-held tip is itself on origin. Correct. |
| `settleParent` | first settle unsettled, push succeeds, second settle clean | Second-settle values replace the first; returns (true, nil). Correct. |
| `settleParent` | unsettled stays after the push | Returns (true, owed). `pushUntilLevel` records the attempt, backs off and retries, because `targetAhead` stays true while landings stand (`targetreads.go:30-31`). Correct. |
| `settleParent` | held standing plus unsettled | Refusal recorded, `errParentRefused`, unsettled dropped from the return. The landing stays in the ledger and `SettleRefused` retries it. Correct. |
| `SettleRefused` | refusal cleared, unsettled non-nil | Returns owed after clearing; caller effect below. LOW finding 1. |
| `landingSettled` | ReadTasks error | (false, err), so RecordLanding warns and records. Correct. |
| `landingSettled` | entry present, status nil or running | false, records. Correct. |
| `landingSettled` | entry done or gone, upstream missing (`ok=false`) | false, records. Correct. |
| `landingSettled` | entry done or gone, `OriginHolds` true | true, records nothing and starts no pusher. Correct. |
| `landingSettled` | entry gone, tip not yet on origin's last-fetched ref | false, records; the tolerant done write settles it later. Correct. |
| `RecordLanding` | settled with a stale `Dropped`/`HandOvers` row for the run | Those rows stay; `payOwedSteps` still pays them. Correct. |
| `owedStreak.note` | three identical owed errors | Warns on the 3rd. Correct. |
| `owedStreak.note` | nil between failures; a changed cause | Each resets the count. Correct. |
| `owedStreak.note` | non-owed or refused result | Returns before `note`. Correct. |
| `owedStreak.note` | volume | Memory is one string and one int. Logs at most one Warn per attempt, at the backed-off interval of up to 5 min. Correct. |

## Findings

1. **LOW · design** · `internal/runpusher/parent.go:693-701` (`SettleRefused`)
   - **Summary:** once `SettleRefused` has cleared the refusal, it now returns `owed(unsettled)`. Its one caller, `settleIfRefused` (`internal/beamcli/dobbydeps.go:363-374`), reads any error as "a refused parent target was not settled". It logs that failure episode and returns `stands=true`, so `restartHubPushers` (`dobbydeps.go:392, 402`) starts no pusher for the target on that tick.
   - **Effect:** the pusher restarts only on the next tick, and the log names the target as unsettled when its refusal was in fact cleared. At the base, the owed error came before the clear, so this is no regression in reach, only a misleading log and a one-tick delay.
   - **Evidence:** `parent.go:693-701`; `dobbydeps.go:363-374`.

No other correctness defect found.

Tool calls:
1. Read `board.go` 300–345 and grep'd the `SettleRefused` callers: I lacked the tail of `writePushed` and the callers of `SettleRefused`.
2. Grep'd the error lines of `fabricengine` Bolt `PullThenCommitWritten`/`CommitWritten` and read `dobbydeps.go` 315–345: to check that the bolt layer keeps `%w` wrapping, and to see the dobby's `SettleRefused` call site.
3. Read `fabricengine/bolt.go` 205–235: to confirm `write.Write()`'s error is returned unwrapped.
4. Read `settleIfRefused` in `dobbydeps.go`: to see how an owed return after a cleared refusal is handled.
5. Read `targetAhead` in `targetreads.go`: to confirm a standing unsettled landing keeps the pusher looping, so the owed-streak count can build up.

I created no throwaway repositories.
