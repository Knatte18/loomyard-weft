```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to a goal point of the board entry, and listed each goal point with the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, so these are the board entry's goal points:
- **G1:** judge every spawned agent, not each task.
- **G2:** estimate the usage of the row's agent from the usage records of earlier runs of that row, recipe and profile.
- **G3:** admit on an account only when its window has room for that estimate before its limit.
- **G4:** when no account has room, the launch waits as a refused launch does.
- **G5:** a row with too few earlier runs falls back to today's forecast.

**Per change:**
- **C1** (`internal/shedrun/usagehistory.go`, its test, the `doc.go` hunk): session-span history and median → G2, G5.
- **C2** (`internal/hubgeom/usagegeom.go`, the hubgeom `doc.go`, the `lymdirs/dirs.go` comment, `pattern/PATTERN-lym-files.md`): history path and the files rule → forced by C1.
- **C3** (`internal/shedadapters/sessionusage.go` `recordSessionSpan` and `LaunchEstimator`, and its test) → G2, G5.
- **C4** (`internal/shuttleengine` `accountroom.go`, `run.go`, `doc.go` and the test): `SetLaunchEstimate`; `ReserveLaunchRoom` takes the expected time; every ask carries it → G1, G4.
- **C5** (`battencli/drive.go`, `battencli/wire.go`, `gatecli/cardfixer.go`, `loomcli/looparm.go`, `loomcli/wiring.go`): callers' wiring → forced by C3 and C4.
- **C6** (`claudeengine` `forecast.go` `fitRefusal` and `forecastOver`, `pickorder.go` `fitOrder`, `accountreserve.go` `admitAndReserve`, `launchroom.go`, and their tests) → G3, G4.
- **C7** (`claudeengine/forecast.go` `usageLimitPercentage`, which replaces the literal 100 in `weekSpent`) → forced by C6's shared limit.
- **C8** (`docs/reference/claude-accounts.md`, `claudeengine/doc.go`): docs → forced by C1 to C6.

**Per decision:**
- **G1:** C4 and C6, partly; see finding 1.
- **G2:** C1 and C3, from a source other than the one the entry names; see finding 2.
- **G3:** C6.
- **G4:** C4 and C6, since a fit refusal reaches the existing wait loop.
- **G5:** C1 and C3, since fewer than three spans gives zero, which skips `fitOrder`.

No change traces to no decision.

**Findings**

1. **BLOCKING, scope.** The first launch of every run never gets the expected-time check, though the entry asks to judge every spawned agent.
   - **Location:** `internal/shuttleengine/claudeengine/accountreserve.go:54`, plus `internal/shuttleengine/claudeengine/launchroom.go:93-96`.
   - **Evidence:**
     - At run start, dobby reserves through `ReserveAccount(kind, model)` (`internal/battencli/accountpick.go:100`), which passes `expected` as `0` to `admitAndReserve` (`accountreserve.go:54`), so `fitOrder` never runs for it.
     - The launch then takes that reservation: `ReserveLaunchRoom` admits at once when `ledger.holdsPending(hub, name, now)` (`launchroom.go:93-96`) and never judges `expected`.
     - The first agent of a run is the row's opening producer. It is the agent most likely to be long, and here it is judged only by the one-hour forecast.
     - The change description says this outright ("The run's first launch still takes the reservation made when its run started, unjudged by its expected time"), but no ruling or added entry accepts the gap.
   - **Fix:** judge the run-start reservation by the first session's expected time. `firstSessionKindAndModel` already knows its row, and the run's recipe and profile are known at start. Alternatively, judge a launch that holds a pending reservation by its expected time before taking it.

2. **MEDIUM, scope.** The estimate is drawn from a new session-history cache that starts empty, not from the usage records of earlier runs that the entry names.
   - **Location:** `internal/shedadapters/sessionusage.go:63-130`, plus `internal/shedrun/usagehistory.go`.
   - **Evidence:**
     - The entry: "estimate the usage of the row's agent from the usage records of earlier runs of that row, recipe and profile".
     - Spans are added only by `recordSessionSpan` at session end in runs after this change. They go into a cache under the hub's `.lym` (`hubgeom/usagegeom.go:16-17`) that a fresh machine starts without.
     - The tracked per-run usage records (`shedrun.UsageDir`, `SessionUsageRecord` with Row, Role, Started and Ended) are never read.
     - So every key stays on the fallback until three new done sessions build up on each machine, and the records of past runs are ignored.
     - The estimate is a time, not usage. The change description justifies that; this finding concerns only the source.
   - **Fix:** seed or derive the expected time from the tracked usage records of earlier runs, kept records included, as the entry asks. Otherwise the parent rules that a session-end cache stands in for them.

Tool calls:
- `sed -n 80,125p internal/battencli/accountpick.go`, to confirm how dobby's run-start `ReserveAccount` call chooses its inputs. The manifest had only its call-site line from the grep.

No throwaway repositories created.
