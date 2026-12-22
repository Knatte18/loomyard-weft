```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff, with each changed function and branch run on concrete inputs.

**List**

| Function / branch | Case run | Result |
| --- | --- | --- |
| `prices` rows and `PriceMessage` | Opus 5.6 and Sonnet 5.6 with mixed cache lifetimes; Sonnet 5.5 cache read only; zero usage; unknown model | Correct |
| `unpricedModelWarnings` | nil or empty `byModel` gives `[]`; share with 0 unpriced is skipped; empty model gives "(none recorded)"; model unpriced only in a fork part is still counted | Correct |
| `ComputeCost` `Warnings` | Window with no tags gives `[]`; model only in unlanded runs gives no warning | Correct against its own doc comment (landed runs only) |
| `RenderCostMarkdown` | nil, one and two warnings | Correct, each its own paragraph |
| `report cost` JSON | Empty warnings | Correct, `[]` |
| `resumedSessionStart` | No session id; record absent (`found` false, ids differ); other session; load error (logged, gives ""); second resume (`SessionStartedAt` wins); older record without the field (`CreatedAt`) | Correct |
| `resumedSessionStart`, session id set but no `ResumeRunDir` | PR-Review or sampler resume whose run directory was swept | **Wrong, finding 2** |
| `launch` | Failed resume then fresh fallback (`freshSpec` has no resume id, so ""); explicit resume retried from the same run directory | Correct |
| `relaunchUnderAccount` | Continue, tenting, login (start kept); fresh, and no transcript then fresh (cleared); repeat of a resumed spec (kept); record write failure (id and start stay a pair) | Correct |
| `relaunchForReprompt` (unchanged) | Same session, same record | Correct, start kept |
| `RunState.sessionStart` | Both set; only `CreatedAt`; unparseable gives zero time, so no span | Correct |
| `finalize`, `reportStoppedSession` | Resumed and fresh records; stop of an already terminal record | Correct |
| `wireHub` `TrackSessionUsage`, `Wait` path | Master of a hub `lym webster run` ends done | Reported |
| `wireHub` `TrackSessionUsage`, stop path, output absent | Dead or timed-out recovery or fixer | Reported as stopped, no span by design |
| `wireHub` `TrackSessionUsage`, stop path, output present | Recovery, verify fixer or plan fixer that finished its work | **Wrong, finding 1** |

**Findings**

1. **BLOCKING, design** (the handler may weigh it as MEDIUM, since the runner is wired as the others are)
   - **Location:** `internal/webstercli/wiring.go:221`. The defect shows through `internal/shuttleengine/stop.go:245`.
   - **Summary:** webster's recovery, verify-fixer and plan-fixer sessions that succeed still leave no usage record and no span, because nothing reports their end.
   - **Trace:**
     - `recover-batch`, `fix-verify` and `fix-plan` start through `Starter.Start` and never call `Wait`. They poll for the report or reply file, then call `StopStrand`.
     - That file is the spec's `OutputFiles`, so on success it exists.
     - `recordStop` then sees `stopOutcome(...) != runOutcomeStopped` and returns `errLeaveRunRecord`. `recorded` stays false and `reportStoppedSession` is never called.
     - The only other report site is `finalize`, which needs a `Wait`. The run directory is removed afterwards, so nothing can report later.
     - Only failed sessions of these kinds are recorded, as "stopped", and those add no span. The estimate for these roles therefore stays unknown.
   - **Consequence:** the board entry's "webster's sessions are missing from what the estimates are made of" still holds for them. `internal/webstercli/doc.go:14` ("each session that ends is recorded … one that ends done in the hub's session history") and the same claim in the change description are false. `checkEndedSessionIsRecorded` misses this because its seeded run has no output files.
   - **Limit:** this is the unbrokered path. I did not trace how the host ends a brokered run.
   - **Evidence:** `internal/websterengine/recoverbatch.go:361`, `:372`, `:995`; `internal/websterengine/planfixer.go:163`, `:171`; `internal/gatefixer/await.go:73`, `:135`; `internal/gatefixer/spawn.go:125-128`; `internal/shuttleengine/stop.go:23-27`, `recordStop`; `internal/shuttleengine/wait.go:2028`.

2. **MEDIUM, design**
   - **Location:** `internal/shuttleengine/crashresume.go:134`
   - **Summary:** a resume that names a session but no run directory loses the session's first start, and its end then overwrites the first start already on record.
   - **Trace:**
     - PR-Review and sampler set `ResumeRunDir` only when the recorded directory still exists. Their own comment says it "may belong to another machine or be swept".
     - `sweepOrphans` removes the directory of a session stopped on purpose once its strand is gone and it is past the age guard.
     - `resumedSessionStart` then returns "" with no log line, so `sessionStart()` gives the resume time.
     - `WriteSessionUsage` replaces `session-<id>.json`, whose `started` held the right first start.
   - **Consequence:** the recorded start is wrong, and so are the hours `sessionSpans` derives for runs the timing report does not time. The change description's "a session that a later run resumes now keeps its first start" does not hold here. These sessions normally end stopped, so the launch estimate is little affected.
   - **Evidence:** `internal/landingshed/prsession.go:77-81`; `internal/loomshed/samplersession.go:265-269`; `internal/shuttleengine/rundir.go:485-503`; `internal/shedrun/usage.go:138-145`; `internal/shedadapters/sessionusage.go:46-60`.

**Tool calls (4; no throwaway repository created)**

1. Grep of the webster and gatefixer wait and stop sites, with `gatefixer/await.go` and `stop.go`'s `stopOutcome` and `StopStrand`: context lacked how webster's non-Master sessions end.
2. `recoverbatch.go` 395-640 and `planfixer.go` 185-232: context lacked what follows the spawn.
3. `looparm.go` `pairShuttleRunner` and `sweepOrphans`: context lacked the sweep's keep rules and the peer runner's wiring.
4. `recoverbatch.go` `awaitTerminal` and every `reportSessionEnd` call site: needed to confirm that no other path reports a finished recovery.
