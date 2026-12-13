# Card 16 — creel-daemon-stage-sweep

**Edit:**
- `internal/creelcli#serveDaemon`

**Extends:**
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `plan:internal/fabricengine#SweepHostStageDirs`
- `internal/creelcli/doc.go`

**After:**
- `7-fabricengine-host-git-verbs`

**Intent:**
D7: the daemon removes every stage directory left in its hub's `lym-host` directory at its start, before it serves a request.
`serveDaemon` calls `fabricengine.SweepHostStageDirs(hubPath)` after it resolves the hub's geometry and before `creelengine.Run`;
a failed sweep is logged with `logger.Warn` and the daemon still starts, since a leftover directory holds only a copy of an index the session writes anyway.
A stage directory is left behind only by a host run killed mid-operation; every other path removes its own (card 7).
A detached host runner outlives a daemon restart, so the sweep skips each directory whose `.lock` a live host run holds (card 7), and a live stage keeps its copy.
`pattern/PATTERN-lym-files.md`'s Temp root bullet on the host's per-stage directories (card 7) gains the sentence that creel's daemon removes its hub's leftover stage directories at its start.
Card 7's test holds the sweep itself; the call here is wiring, so no test is planned.

**ImpactSummary:** One call at the daemon's start, before it serves; a failure only logs.

**Commit:** 16: Sweep leftover host stage directories at creel's daemon start
