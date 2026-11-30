```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed. I found one issue.

**LOW**: the doc of `passTrigger.Advanced` (`internal/dobbyengine/passes.go:158`) is stale after F3.
- It still reads "Advanced is the exit, read this tick, of a pass that moved the run on or refused to continue it."
- F3's proposal updated only the `exitsRead` doc and missed this twin. The fix now keeps `d.exitsRead` until a tick finishes planning.
- Concrete case: tick N collects the exit and then `deps.Runs` fails. Tick N+1 sets `Advanced` from an exit read on tick N, not "this tick".
- A wording such as "the exit, read and not yet planned, of a pass …" matches the new `exitsRead` doc.

I found nothing else against F2, F3's behaviour, F5, F6, F7 or F8:
- **F3:** a kept exit cannot meet a newer flight for the same slug. Every spawn site runs in or after a `drivePasses` that got past planning, and a tick that fails earlier returns before them. A run that is unlisted, done or covered when planned drops its exit at the clear.
- **F8:** the wait assertion is deterministic. The exit channel is ready or closed before `sleep` looks, and the fake clock does not move during a tick.

Tool calls:
1. Bash grep over `doc.go`, `PATTERN-daemon-wakeups.md` and the non-test sources for exit wording, "this tick" and spawn sites. My context lacked `doc.go`, the PATTERN file and a full list of spawn sites.
2. Read `doc.go` lines 68-79. My context did not hold that paragraph.
