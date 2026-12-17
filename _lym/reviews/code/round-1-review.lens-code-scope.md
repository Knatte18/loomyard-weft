```yaml
lens: code-scope
outcome: reported
```

Task: review lens code-scope, tracing the diff's changes to the decisions that ask for them.

## Decisions

The answer key is the decision record alone, so the decisions are the goal points of the board entry. There are no `Added after Discussion` entries.

- **G1**: `Claude.ParseEvents` reads the `StopFailure` hook line, so an API error in a session's first own turn reaches `ReadAgentActivity`.
- **G2**: bound how long `stands=loop` holds over an `idle-stalled`/`api-error` session: nudge or restart it, or halt as `transient-stop`, when it stays stalled.

## Changes and what they trace to

| # | Change | Traces to |
| --- | --- | --- |
| C1 | `activity.go`: `newestTurnEnd`, `newestAPIErrorTurnEnd`, `readRunActivity` and the `ReadAgentActivity` doc | G1, by another route (S2) |
| C2 | `activity_test.go`: the new double line and two rows | forced by C1 |
| C3 | `apierrorretry.go`: `boundAPIErrorStall`, `apiErrorStallBound`, `stallResentAt` | G2, partly (S1) |
| C4 | `apierrorretry.go`: the `limited` exclusion for usage-limit stalls | narrows G2 (S3) |
| C5 | `apierrorretry_test.go`: new and renamed rows | forced by C3 and C4 |
| C6 | `doc.go`, `spec.go`, `wait.go`: contract text on zero retries | forced by C3 |
| C7 | `wait.go`: two sentences on "a result with an error" merged into one | forced: C6 adds a line to a file that may only shrink; meaning is kept |
| C8 | `stall-watch-holes.md` and the research `README.md` | forced by `PATTERN-research-preamble` |

No change is unrequested scope.

## Decisions and what builds them

- **G1**: C1 and C2 build the outcome. No change builds the named means, `ParseEvents`.
- **G2, nudge**: built by C3.
- **G2, restart**: built for weaver attempts by existing code. `OutcomeAPIError` is a lost attempt, and `nextAttemptRung` retries it on the same rung (`internal/weaverengine/run.go:615`).
- **G2, halt as `transient-stop`**: built by no change (S1).

## Findings

**S1. MEDIUM, scope, `internal/shuttleengine/apierrorretry.go:203`**
- **Summary:** a stall the re-send does not clear ends `OutcomeAPIError`, but outside the weaver that does not halt as `transient-stop`, as G2 asks.
- **Evidence:**
  - Specs with no `APIErrorRetries` include every seat table, the burler review and fix, and the Webster Master. These can now end with this outcome after an ordinary API error.
  - `internal/shedadapters/multillm.go:228` returns `unrecognized shuttle outcome`, wrapping no transient sentinel. So do `burlerreview.go` and `burlerfix.go` (their `default` branches) and `internal/websterengine/runlevel.go` (its `default` branch).
  - `internal/shedtransient/shedtransient.go:56` marks `TransientAgentAPIError` only for `ErrAgentDiedOnAPIError`, which `multillm.go`'s `diedError` adds only to died runs.
  - The change description names only the weaver's handling.
- **Fix:** have these callers map `OutcomeAPIError` to an error wrapping `ErrAgentDiedOnAPIError` with `Result.APIError`, or to their retry branch.

**S2. LOW, scope, `internal/shuttleengine/activity.go:304`**
- **Summary:** G1 names `Claude.ParseEvents` as the reader of the `StopFailure` line; the diff leaves it unchanged and reads the line through `ParseSessionSignals`.
- **Evidence:**
  - `internal/shuttleengine/claudeengine/events.go:37` still handles only `Stop` and `PreToolUse`.
  - The outcome G1 states is met, and `_lym/landing/summary.md` ("The event parser stays as it is") gives a sound reason. No `Pattern-Departure:` trailer or record entry covers the difference.
- **Fix:** keep the code. Only the parent can record the departure.

**S3. LOW, scope, `internal/shuttleengine/apierrorretry.go:184`**
- **Summary:** G2 asks for a bound over any `idle-stalled`/`api-error` session, but a usage-limit stall keeps no bound short of the run deadline.
- **Evidence:**
  - The corpus case `claudeengine/testdata/corpus/usage-limit-turn-end/case.yaml` reads a usage limit as exactly `idle-stalled`, cause `api-error`. It also says `ParseEvents` reads no event from that line.
  - `wait.go:370` asks the account switch, which starts the limit wait, only for a held turn end. A limit reported only by `StopFailure` yields none, so that wait does not start from it.
  - The change description states the exclusion and its reason.
- **Fix:** bound the stall by the limit's reset, or have the parent accept the exclusion.

## Tool calls

1. `weaverengine/record.go` (`endAttempt`), a search for lost-attempt handling, and a search for the `wait.go` ratchet entry, which found nothing in the paths searched. My context held `classifyAttempt` but not what follows a lost verdict.
2. `weaverengine/run.go:495-620`: the retry and stop decision after a lost attempt, one hop past `classifyAttempt`.

I created no throwaway repository.
