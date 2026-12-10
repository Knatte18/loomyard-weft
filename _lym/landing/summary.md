# Let the prime's orch and dobby drive a beam with no orch of its own

Every beam ran its own orch and dobby, so each sub-project used as an umbrella branch needed its own orch and dobby, even when the prime's could drive it.
A beam is now either **root-driven** or **self-driven**.

## What changes

- **The board records the mode.**
  A beam project carries `root_driven`, which only the owner setter writes.
  A record without the field reads as self-driven, so existing beams keep their behaviour.
  A root-driven beam records no `owner_machine`.
  It reads the owner of the worktree above it, so it moves with root.
  `boardengine.DrivingBeam` resolves the self-driven beam whose dobby drives an entry, skipping root-driven beams; the prime is the empty slug.
- **`lym beam create` makes a root-driven beam.**
  The owner write sets the mark only on a project that becomes a beam in that write.
  A project that is already a beam keeps its mode, and a re-run skips the owner step.
- **The driving dobby takes the beam's work.**
  `DobbyParents.DriverOf` maps a run's or task's parent past root-driven beams.
  The dobby above therefore starts the beam's released tasks and lists their runs and landings.
  It counts them against its own `beam.max_runs` and catches up their pairs.
  Triage notes, autonomy offers and fast lanes follow `DrivingBeam` the same way.
  Tasks still fork from the beam's branch and land back into it: the fork parent and the landing target are unchanged.
- **The driving dobby asks the beam's landing.**
  The landing step runs for the dobby's own beam and for each root-driven beam it drives whose pair is present on this machine.
  `CanLand` and `Land` now take the beam slug, and `Deps.DrivenBeams` lists the driven beams.
  Each driven beam keeps its episode in `State.DrivenLands`.
- **The orch above is the parent.**
  `hubgeom.DriverOf` feeds `ParentOrchName` and the autonomy module's run-post routing.
  A run under a root-driven beam names the driving worktree's orch as its parent, and its posts go to that orch.
- **No dobby or orch of its own.**
  `lym beam start --all` and `lym beam status` leave root-driven beams out.
  A bring-up of a root-driven beam is refused, naming `lym beam start` in the prime and `lym adopt <beam>`.
  The pawl run's Beam-Up step brings up nothing for it, and Beam-Await reads the driving dobby's liveness.
- **Adopt.**
  `lym adopt <beam>` records the owner and clears the mark, so the beam becomes self-driven with its own orch and dobby on that machine.
  `lym adopt root` moves a root-driven beam's runs and its tasks' runs along with root.
  `lym adopt --all` no longer names root-driven beams, since they move with root.
- **Views.**
  The rendered README and project files end a beam's heading with `BEAM · root-driven` or `BEAM · self-driven`.
  `lym board list --text` adds a column holding the same word, shown when the listing holds a beam.
  `lym board get` adds `driven` to a beam project's envelope.
  The glossary entry for **beam** defines both terms; the README and the overview describe them too.

## Design decisions

- A nested root-driven beam is driven by the nearest self-driven beam above it, not always by the prime.
  This follows the rule that the prime dobby drives a task only when the nearest self-driven beam above it is root.
- `lym adopt <beam>` makes the beam self-driven on whichever machine runs it, the machine that owns root included.
  Naming the beam is how an operator asks for its own orch and dobby.
- The prime's VS Code workspace already lists every pair of the hub, so a root-driven beam's worktree shows there with no change.
  The beam's own workspace file is still generated.
- Two gaps are left for a follow-up change.
  The describer agent does not rewrite a root-driven beam's change description after member landings.
  Beam-Await's dobby-down notice still names `lym beam start <beam>` for a root-driven beam.
- A member of a root-driven beam that is flagged ready is held by the fork's existing refusal.
  The driving dobby posts that refusal once and backs off.
  A self-driven beam's dobby holds such starts without trying them.
- The get envelope and its member rows moved from `internal/boardcli/cli.go` to `getoutput.go`.
  `internal/beamcli/dobbydeps.go` hands its landing seams to `dobbybeamland.go`.
  Both files shrank, and their file-length entries were lowered.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

A beam made by the new `lym beam create` is written to the board as root-driven.
A binary from before this change reads that beam as self-driven and would start a dobby and orch for it.
Reverting the landing commit leaves those records in place.
