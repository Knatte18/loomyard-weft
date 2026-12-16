# Start the orch outside tenter so a tenting hub can restart it

With `shuttle.tenting` on, a `lym beam stop --all` followed by `lym beam start` in the prime brought the dobby back but not the orch.
Every launch path in `internal/shuttleengine` decided confinement from the tenting switch alone, so the orch's launch was wrapped in tenter.
The orch runs in the prime, whose git dir is the code store's common dir, and a session start under tenter there is refused.
That refusal is deliberate, so a hub with tenting on lost its orch at every restart.

## The change

- `shuttleengine.Spec` gains `OutsideTenter`, a flag that keeps every launch of the run outside tenter whatever the switch says.
  `RunState` records it at spawn as `outsideTenter`.
- The launch paths ask the new `Runner.specConfined`, which is `launchConfined` unless the spec keeps the launch outside.
  These paths are a fresh launch through `prepareLaunch`, a relaunch and the resume of an interrupted run.
  `checkResume` reads the same answer, so a resumed transcript is carried into the real account directory, not the confined one.
- `TentingChanged` and the waiting run's `restartOnTentingChange` treat a run whose record keeps it outside as wanting no tenter.
  A change of the switch therefore never restarts the orch into tenter.
- A reed revival of a strand whose run record keeps it outside replays the stored line as with the switch off.
  The stored wrap is dropped, no check start runs, and the record is marked untented.
- `orchcli.orchSpec` sets `OutsideTenter`, in the prime and in a beam.
- The package docs of `shuttleengine` and `orchcli` and the tenting paragraph of `docs/overview.md` say the orch starts outside tenter.

Every other session keeps its confinement, and the prime refusal still stands for any other launch or revival in the prime.

## Design decisions

- **The orch is kept outside, not given the common dir.**
  The task offered two fixes: start the orch unconfined, or grant the prime's common git dir so a tented start there passes.
  The grant would give a tented session write access to the code store's objects, refs and logs,
  which `PATTERN-tent-git-writes` forbids.
  creel already treats the orch as running unconfined by design.
- **A flag on the spec, kept in the run record.**
  The flag is not tied to the orch's role name inside shuttle, so shuttle hard-codes no role.
  Kept in the record, it holds across a restart on a switch change and across a reed revival,
  which have the record but not the original spec.
- **`launchWithTenter` is unchanged.**
  A launch kept outside reaches it with `confined` unset.
  When a tenter is found it returns the launch unchanged without a warning.
  When the switch is on but no lym binary runs tenter, it logs the same warning as for any other launch.
- **Both ratcheted files stay at their length.**
  `internal/shuttleengine/run.go` and `internal/orchcli/start.go` sit at their file-length ratchet entries.
  Each new field line replaces a blank line between field groups of the same struct literal.

## Tests

- `TestTentReach` gains a launch row in the prime with `OutsideTenter` set.
  It starts with no check start and no socket check, and its record has `Tented` false and `OutsideTenter` true.
  The prime rows without the flag are still refused.
- `TestRunner_TentingChanged` gains a row where the switch turns on over a record that keeps its session outside, and wants no restart.
- `TestRevivalLine` gains a row where the switch is on and a tenter is found for a tented record that keeps its session outside.
  The stored wrap is dropped, no check start runs and the record ends untented.
- `TestStart_NoStrandLaunchesAndSpawnsWatcher` asserts that the orch's spec keeps it outside tenter.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
