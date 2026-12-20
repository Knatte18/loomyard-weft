```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**Function and branch list**

- `DriverRecords.lastSeen`, `innerrun_haltquiet.go:35`
  - Beat absent and session found: returns session at, true. Correct.
  - Beat found and session newer: returns session. Correct.
  - Tie: returns the beat. Correct.
  - Neither found: false. Correct.
  - Beat stat error: returned. Correct.
  - Beat fresh while `Session()` fails (shuttle config load error, or a non-NotExist `ReadDir` error on the run root): the error discards a beat that alone proves liveness. Not correct, see F1.
- `DriverLive`, `:55`
  - Record 30s old: true. 90s old: false. 100s in the future: false. None found: false, nil. Correct.
  - Error: passes through `lastSeen`'s error. Not correct, see F1.
- `strandSeenSinceNone`, `:69`
  - Session write 1h after the none marker: true.
  - Session write before the marker and beat before it: false.
  - Marker absent: true.
  - Neither record found: false.
  - Correct, bar the late SessionEnd case in F3.
- `HaltQuiet`, none-result branch: it reaches `strandSeenSinceNone` only after the earlier checks, so the cost is paid late. On error it returns false with the error, so the halt is not quiet. Correct as written, but it inherits F1.
- `ReadStrandHookActivity`, `activity.go:188`. Correct on every input I tried:
  - Root absent: zero, false, nil.
  - Root is a file: error returned.
  - Non-directory entries (`run-ended`): skipped.
  - The manifests directory (no run.json): skipped without a log.
  - Undecodable run.json: skipped, with one episode log.
  - A record whose `EventsPath` is empty: the stat of `""` fails, so it counts nothing.
  - An events file that is absent but a stamp that exists: the stamp's time is used.
  - Several driver runs, dead and live: the newest file wins.
  - Runs of other strands: ignored.
- `childDriverRecords`, `dobbyreads.go:589`. The anchor and config agree with where the driver's runs are created:
  - Untented: the driver runner is built from `ConfigDirs(location)` and `reedGeom.AnchorPath`, which is `l.AnchorPath()` (`loomcli/wiring.go:660-670`, `hubgeom.go:126`).
  - Tented: the broker host spawns lym with `cmd.Dir = location.AnchorPath()` and reads the root through the same `RunDirRoot` (`strandbroker/handlereffects.go:155`, `handlerfacts.go:77`).
  - `IsDriverStrand` accepts the strand name the run's record carries (`run.go:783`). Correct.
- `childDriving`: with the lock not held, a live record gives `beatLive` true. On error the caller logs once and leaves `ChildDriving` false (`dobbyreads.go:431-436`). Correct, apart from F1 and F2.
- `TestHaltQuiet` new row: beat at -1h, session at +1h. The session is newer than the marker, so the halt is not quiet and want is false. Correct.

**Findings**

- **F1 — MEDIUM — design** — `internal/battenshed/innerrun_haltquiet.go:35-47` (`lastSeen`) and `internal/battencli/dobbyreads.go:589-597`
  - `lastSeen` always calls `Session()` and returns its error even when the beat it already read is fresh.
  - Evidence: `lastSeen` reads the beat at `:36`, then returns the `d.Session()` error at `:40-43`. `childDriverRecords` loads the shuttle config and scans the run root on every call. `DriverLive` and `strandSeenSinceNone` return that error, and `dobbyreads.go:431-446` then logs it and leaves `ChildDriving` and `ChildHaltQuiet` false.
  - Effect: before this change, a live waiter beat skipped probe passes, and a beat newer than the marker unspent the revive. Now an unreadable shuttle config or run root turns the case that worked into a probe pass at every tick.
  - The config load and directory scan also run on every tick even when the beat alone decides.
  - Fix direction: read the beat first and return when it alone decides. Or treat a `Session()` failure as not found, logged per episode, so it never hides the beat.
- **F2 — MEDIUM — design** — `internal/battenshed/innerrun_haltquiet.go:55` (`DriverLive`) against the hook writers
  - The goal's case 1 is closed only for gaps under `DriverBeatStale` (90s) between hook writes. A tool call longer than that writes nothing until it ends, and neither does a long model turn.
  - Evidence: Claude's `buildSettings` touches the stamp only in PostToolUse, PreCompact and PostCompact, and its PreToolUse entries are guard rows that write nothing (`claudeengine/settings.go:584-596`, `:604-611`). Codex touches the stamp only in PostToolUse (`codexengine/command.go`, `hookSettings`).
  - Effect: while a driver handles a yield or error stop with a long tool call such as `lym gate test`, the reading goes stale. The dobby then gives a probe pass at every probe tick until the next hook write (`dobbyengine/passes.go:232`).
  - The summary's "probes once" does not hold. The design note admits long thinking but never names long tool calls.
- **F3 — LOW — design** — `internal/battenshed/innerrun_haltquiet.go:69` (`strandSeenSinceNone`)
  - Claude's SessionEnd hook can append to the events file after the strand's reed row is gone (`claudeengine/settings.go:592`, the `SessionEnd` recording).
  - If a pass writes the none marker inside that window, the later SessionEnd reads as a strand seen since none. The halt then costs one extra pass before the marker is rewritten (`:183-185`).
  - The same write keeps `childDriving` true for up to 90s after the session ended. That matches the old beat's own stale window, so it is not raised.

Tool calls:

1. `sed -n 60,100p internal/battenshed/innerrun_haltquiet.go`: the rest of `strandSeenSinceNone` and the marker comparison, which the diff hunk showed only in part.

No throwaway repositories created.
