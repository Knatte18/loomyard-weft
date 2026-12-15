```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the goal points of the board entry.

**Decisions** (the goal points under `## Goal`; the record holds no `Added after Discussion` entry)

- G1: the watcher reads its config again on each tick, or when the file changes.
- G2: `lym orch status` prints the thresholds the watcher is using.
- G3: until then, `lym config orch` says that a running watcher needs a restart.
- G4 (Related): a `defer` reply to a hard request is ignored while `lym creel post --reply` answers `ok: true`; the answer could say that the defer was refused.

**Per change**

| Change | Traces to |
|---|---|
| `watcher_config.go`: `ConfigReader`, `WatchConfig`, the reload half of `refreshConfig`; the `config` field and the call in `watcher.go` | G1 |
| `watch.go`: wires the reader, and sets `c.cfg` so the watcher's relaunches use the loaded config | G1; the relaunches are the watcher's own use of its config, so this is no extra scope |
| `state.go`: the two threshold fields; the recording half of `refreshConfig`; `recordExit` clearing them at a watcher's start | G2 |
| `status.go`: the two envelope fields and the help text, shortened in the second commit | G2 |
| `doc.go`: the config-follow paragraph | forced by G1 and G2 |
| `pause.go` and `watcher.go`: `unpausedSince` moved unchanged | forced by G1: `watcher.go` sat at its ratchet entry of 1221 lines and the G1 hunks add 5, which `PATTERN-file-length` refuses |
| `filelength_test.go`: the entry goes from 1221 to 1213 | forced by the move; it tightens the check |
| `watcher_config_test.go` | G1, and the recording half of G2 |
| `cli_test.go`: the two status cases | G2 |

No change traces to no decision.

**Per decision**

- G1: built by the reader, its wiring and its test.
- G2: built by the state fields, the status fields and their tests.
- G3: no change builds it, and none is needed. The point is worded "Until then", and G1 lands in this same diff. Not a finding.
- G4: no change builds it. See the finding.

**Findings**

1. MEDIUM, class `scope`, `internal/orchengine/watcher.go:618`: the diff leaves the entry's defer point unbuilt.
   - The watcher still only logs "defer ignored, only a soft cycle may be declined" and tells the orch nothing, so the orch goes on believing that the cycle is deferred.
   - Evidence: `internal/orchengine/watcher.go:616-619`, which the diff does not touch; the `## Related` section of `_lym/discussion/decision-record.md`; the `## Not addressed` section of `_lym/landing/summary.md`, which admits the omission.
   - No added entry or ruling takes the point out of scope, and neither commit message mentions it.
   - For the severity call: the entry puts this under "Related", not "Suggested fix", and words it as "could", so the ask is weak. Leaving it to the parent to rule on or file as its own task is a reasonable outcome.

Tool calls: none. No throwaway repository was created.
