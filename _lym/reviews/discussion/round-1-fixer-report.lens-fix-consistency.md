```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the changed text still agrees with the decisions, criteria, rows and support-log entries next to it, and looked for twins left unchanged.

1. **MEDIUM**: the changed D7 lock bullet now covers only "one test per lock with an exported holder", naming three locks. Three siblings still say every lock gets a test:
   - D7's Rationale: "The destruction gate and the locks keep one test each because they are flow shapes no core row can stand in for".
   - `support-log.md:90`: "one broad test per lock and one table-driven gate test keep the safety cover".
   - Ledger Q5 at `support-log.md:106`: "One table-driven gate test and one test per lock".
   - Locks the verbs take that have no exported holder now have no interleaving test, and nothing states that. Examples are the hub workspace, origin, move and replay locks, which D8 keeps as "the locks a verb takes".
   - Evidence: the changed text at `decision-record.md:177` against the unchanged D7 Rationale and the two support-log lines.

2. **MEDIUM**: the new D7 lock bullet has each test wait "until a lock-wait test hook shows the verb blocked on the lock". Two unchanged siblings say D7's tests drive only the exported API:
   - D7: "Each drives only the exported API and asserts through engine-exported errors…".
   - D1: "D7's tests drive only the exported API that exists there".
   - Such a hook, `AwaitLockWaitForTest`, lives in `internal/fabricengine/export_test.go`, so it is not exported API.
   - Its doc says it signals only "when a merge verb, a pull or a replay is about to wait". The records write lock, pair push lock and remote-refs waits the bullet names may not be among those, so D7's exported-API-only rule now contradicts the bullet.

3. **LOW**: the Constraints line at `decision-record.md:238` still reads "D4's exceptions keep both files' git calls where they are". The rewritten D4 bullet no longer frames anything as an exception. It now states that no engine file parses git output and that only `destroy.go` and `housekeeping.go` run git through `gitexec`. The line should name that rule instead of "D4's exceptions".

4. **LOW**: D3's changed bullets moved ownership tokens out of the mutation record into a new engine-private store. Two siblings still describe the old arrangement:
   - D3's Rationale: "The guard and mutation record bullets hold PATTERN-fabric-boundary's destruction chokepoint". It now needs to name the token store beside the record.
   - `support-log.md:51`: "ownership tokens stay in the mutation record (D3)". This is past-round history, so it can stand, but it reads as current against D3.

Tool calls beyond context:
- One grep of `decision-record.md` and `support-log.md` for stale twins of the changed text: old engine target, hooks path, ownership token, per-lock tests, reanchor, the parsing exception, once a phase. My context held the support log only in part.

Throwaway repositories created: none.
