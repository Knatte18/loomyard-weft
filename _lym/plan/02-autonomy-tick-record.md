# Card 2 — autonomy-tick-record

**Create:**
- `internal/autonomyengine/doc.go`
- `plan:internal/lymdirs#AutonomyDirName` -> `const AutonomyDirName = "autonomy"`
- `plan:internal/autonomyengine#ProgramName` -> `const ProgramName = "AUTONOMY"`
- `plan:internal/autonomyengine#StaleAfter` -> `const StaleAfter = 5 * time.Minute`
- `plan:internal/autonomyengine#Sender` -> `func Sender(shortname, beamSlug string) (string, error)`
- `plan:internal/autonomyengine#Paths` -> `type Paths struct`
- `plan:internal/autonomyengine#PathsAt` -> `func PathsAt(anchorPath string) Paths`
- `plan:internal/autonomyengine#TickRecord` -> `type TickRecord struct`
- `plan:internal/autonomyengine#TickRecord.FreshAt` -> `func (r TickRecord) FreshAt(now time.Time) bool`
- `plan:internal/autonomyengine#WriteTick` -> `func WriteTick(paths Paths, at time.Time) error`
- `plan:internal/autonomyengine#ReadTick` -> `func ReadTick(paths Paths) (TickRecord, bool, error)`
- `plan:internal/autonomyengine#TestTickRecord_FreshUntilStaleAfter` -> `func TestTickRecord_FreshUntilStaleAfter(t *testing.T)`

**Extends:**
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `internal/lymdirs/doc.go`
- `internal/lymdirs#BeamDirName`

**Intent:** Create the autonomy module's package, `internal/autonomyengine`, with what the reroute rule in `internal/orchroute` and creel's daemon read of it.
This card fixes the seat the decision record leaves to the plan (see the overview's Shared Decisions):
the package never imports `internal/creelcli`, `internal/orchroute` or `internal/orchcli`, so `orchroute` and `creelcli` may import it for `StaleAfter` and the tick record.

`doc.go` states the package's role: the autonomy module every dobby runs once a tick, its sender, its directory and the tick record, and that later cards add its dispatch.
`lymdirs.AutonomyDirName` names the module's directory beneath a worktree anchor's `.lym`, beside `BeamDirName`; its comment says it holds caches a fresh machine starts without.
`pattern/PATTERN-lym-files.md`'s list of run-related caches under `.lym` gains the module's tick record, relay record and forward files.
`ProgramName` is the one named constant both sender names come from.
`Sender` returns `<shortname>:AUTONOMY` for the prime's dobby (empty beamSlug) and `<shortname>:<slug>:AUTONOMY` for a beam's, through `agentname.FormatScopedProgram`.
`Paths` holds the module's directory and the paths under it: the tick record `tick.json` and its lock, the relay record `relay.json` and its lock, and the forwards directory `forwards`; `PathsAt` roots them at `<anchorPath>/.lym/autonomy`.
`StaleAfter` is several dobby ticks: its comment says the reroute applies and creel's fallback sweep holds off only while the tick record or a mark is younger than it.
Its comment also states the bound it rests on: a dobby ticks at least once per batten `notice_probe_s` (30 seconds by default) and its idle backoff stops at one minute,
so a live module stays fresh unless a hub sets `notice_probe_s` to `StaleAfter` or more.
Such a hub reads every module as stale, and its runs' posts fall back to the orch as at `off`, which settles nothing without the operator.
`TickRecord` holds the time `At` of the module's last tick whose mailbox read succeeded.
`WriteTick` writes it through `internal/state` (`state.WriteJSON`), and `ReadTick` reads it through `state.ReadJSON`, answering found false for an absent record.
`FreshAt` reports whether `now` is less than `StaleAfter` after `At`.

`TestTickRecord_FreshUntilStaleAfter` is tier0 and adds about 0.05 seconds to one tier0 run.
It writes a record under `t.TempDir()` at a fixed time, reads it back, and checks `FreshAt` true one second before `StaleAfter` has passed and false at it, and found false for an absent record.

**ImpactSummary:** Only the cache list of one PATTERN background file grows; everything else is new.
