```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff to the decisions that ask for it. Result: every change traces to the goal. There is one finding, LOW, on the change description. I created no throwaway repository.

**Decisions.** The answer key is the decision record alone. It has a `## Goal`, no `Added after Discussion` entries and no rulings.

- **G1:** a tool call longer than `shedverbs.DriverBeatStale` must not make an llm driver read as not driving. This needs a record that a running tool call keeps fresh, outside the engine hook files.
  - Claude: built by changes A, B and C.
  - Codex: no change builds it, but no Codex driver can exist, so nothing is missing.
    - `internal/loomcli/driverspec.go:62-63` sets `ForkSubagents` and requires `background-wake`.
    - `codexengine` declares no `Supports`; my search of the package finds none.
    - `meetsAll` and `unmetRequirements` (`internal/shuttleengine/requires.go`) refuse an engine without it at Start.
- **G2:** the second Goal paragraph quotes the earlier arbiter ruling, which accepted the gap with one doc sentence.
  - This is background on why the work was left for its own task, not a request. The sentence was already in the tree at the base.
  - Change D rewrites it to hold only for a session without a beat, which G1 forces.

**Changes**

| Change | Traces to |
|---|---|
| A. `SessionBeatFileName` constant (`internal/shuttleengine/activity.go:17-21`) | G1 |
| B. Status line touches the beat: `statusline.go` field and prefix, `claudeengine.go:334` | G1 |
| C. The liveness reading counts the beat (`activity.go:220`) | G1 |
| D. Rename to `ReadStrandSessionWrites` with its caller in `dobbyreads.go:597`. Doc edits in `battenshed`, `battencli`, `dobbyengine/passes.go`, `shuttleengine/doc.go`, `claudeengine/doc.go` and `codexengine/doc.go` | Forced by A–C, since the old name and docs said that only hooks write the records |
| E. Tests: a new row and the fixture's `beatWritten`, the expected command in `accountenv_test.go`, a beat assertion in `statusLineRows` | Forced by A–C |

`OpenLaunch` and the operator's own session keep no beat. That fits the goal, because a driver launches through `Prepare`.

An idle but open driver now also reads as live. This follows from the timer-based record and the change description states it, so it is not separate scope.

**Findings**

1. **LOW, class `consistency`, `_lym/landing/summary.md`, `## Design decisions`.**
   - **Summary:** the bullet "The gap stays open for a driver on Codex, whose engine leaves no beat" describes a case that cannot occur. A Codex driver is refused at Start, so the description reports an open gap in the goal that does not exist.
   - **Evidence:** `internal/loomcli/driverspec.go:62-63`; `meetsAll` and `unmetRequirements` in `internal/shuttleengine/requires.go`; no `Supports` in `internal/shuttleengine/codexengine`. `internal/loomcli/start_driver_test.go:71-86` covers a Codex driver only through a fake starter, which skips that refusal.
   - **Fix:** say that the Codex engine leaves no beat, and that this costs nothing today because a driver needs forks and background wake, which that engine does not declare.

**Tool calls**

1. A search for `RequirementBackgroundWake`, `Supports` methods and Codex driver mentions. My context showed that the driver requires background wake, but not which engines meet it.
2. A read of `start_driver_test.go:55-125` and `requires.go:1-140`, with a search of `codexengine` for `Supports`. My context lacked the refusal logic and proof that Codex declares no capability.
