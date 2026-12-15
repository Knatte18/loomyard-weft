```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions (lens code-scope).

**Decisions**

The answer key is a decision record alone. It has no `Added after Discussion` entries and no `## Rulings` section.

| Decision | Source | Built by |
|---|---|---|
| G1: the watcher reads its config again on each tick, or when the file changes | Suggested fix, bullet 1 | C1, C2 |
| G2: `lym orch status` prints the thresholds the watcher uses | Suggested fix, bullet 2 | C3 |
| G3: until then, `lym config orch` says a running watcher needs a restart | Suggested fix, bullet 3 | None. The bullet is conditional ("Until then"), and C1 ends the condition, so this is not a gap. |
| G4: the answer to a `defer` on a hard request could say it was refused | Related | None. See finding 1. |

**Changes**

| Change | Traces to |
|---|---|
| C1: `ConfigReader`, `WatchConfig`, `refreshConfig`, the `config` field and the call in `tick` | G1 |
| C2: `watch.go` wires the reader and updates `c.cfg`, so relaunches use the reloaded config | G1. These relaunches are the same watcher's use of its config. |
| C3: `State.WatcherSoftThresholdTokens` and `WatcherThresholdTokens`, the reset in `recordExit`, and the status fields and help | G2 |
| C4: the `battencli` overview draws the recorded thresholds, plus one test row | Forced by C1. The overview loads its thresholds once, at `overview.go:875`. A watcher that now changes thresholds while running would leave that line wrong. |
| C5: `unpausedSince` moves from `watcher.go` to `pause.go` | Forced by C1. `watcher.go` is on the file-length ratchet and may not grow (PATTERN-file-length). |
| C6: the ratchet entry drops from 1221 to 1213 | Forced by C5. The entry must equal the shrunken count. It is tightened, not loosened. |
| C7: `watcher.Run` takes `c.sleep` in place of `time.Sleep` | Forced by the test of C2. Production sets `c.sleep = time.Sleep` (`cli.go:354`), so behaviour is unchanged. |
| C8: `watcher_config_test.go`, the watch and status tests, and the `doc.go` paragraph | Tests and docs of C1 to C3 |

No change is unrequested scope.

**Findings**

1. **MEDIUM, class `scope`**
   - **Location:** `internal/orchengine/watcher.go:616-620`
   - **Summary:** G4 is not built. A `defer` reply to a hard request is still only logged and dropped, so the orch still believes the cycle is deferred.
   - **Evidence:**
     - `_lym/discussion/decision-record.md:44-46` describes the problem and says "The answer could say that the defer was refused."
     - `watcher.go:617-619` logs "defer ignored, only a soft cycle may be declined" and continues, with no message to the orch.
     - `_lym/landing/summary.md`, under `## Not addressed`, leaves it out because telling the orch "needs a message of its own". No ruling or added entry in the record accepts that.
   - **Weighing it:** the entry puts this under "Related", not "Suggested fix", and words it as "could". The handler may therefore judge it optional.
   - **Fix:** either have the watcher post a short refusal to the orch when it ignores such a `defer`, or defer the omission to the run's parent for a ruling or a separate board note.

2. **LOW, class `consistency`**
   - **Location:** `_lym/landing/summary.md`, `## What changes`
   - **Summary:** The change description leaves out C4, the overview change, which is visible to the operator.
   - **Evidence:**
     - `internal/battencli/overvieworch.go:149-154` now prefers the watcher's recorded thresholds over the configured ones.
     - The summary's three bullets cover only the watcher, its relaunches and `lym orch status`.
   - **Fix:** add a bullet saying the overview's orch line draws the thresholds the running watcher recorded, and falls back to the configured ones.

Tool calls: none. I created no throwaway repository.
