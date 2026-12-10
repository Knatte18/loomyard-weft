# Let the prime orch and dobby drive a beam with no orch of its own

A beam is now either root-driven or self-driven.
A root-driven beam runs no orch or dobby of its own:
the orch and dobby of the nearest self-driven worktree above it drive its tasks, the prime's at the top.
Its tasks still fork from the beam's branch and land back into it.
Until now every beam ran its own orch and dobby,
so a beam used only as the umbrella branch of a sub-project needed an extra orch started for it.

## What changes

- **Board record.** A task gains a `root_driven` field, replayed and cleared like the other beam fields.
  `boardengine.DrivingBeam` returns the nearest open self-driven beam above an entry, passing root-driven ones,
  and `boardengine.RootDrivenBeams` lists the open root-driven beams.
  `RootDrivenBeams` leaves out a done beam, and the driver walk passes over it to the open self-driven beam above;
  the board views still label a done root-driven beam `root-driven`.
- **`lym beam create`** records a new beam root-driven.
  An existing beam keeps its self-driven mark, and a rerun over a recorded beam writes no owner.
- **Ownership.** A root-driven beam records no owner of its own and moves with the owner of the worktree that drives it.
  `Owners.AdoptSubject` names that worktree for the beam and for each task under it, root at the top,
  and `lym adopt root` moves the runs of a root-driven beam under the prime and its tasks.
- **`lym adopt <beam>`** clears the mark and records the adopting machine as owner,
  so the beam becomes self-driven with its own orch and dobby there.
  `lym adopt --all` takes root and every open self-driven beam, passing root-driven ones.
- **Dobby and orch.** Each place that picks a run's driver now walks past root-driven beams.
  The dobby's run lists, start step and slot count use `DobbyParents.DriverOf`,
  the orch's run settings and run posts use `hubgeom.DriverOf`,
  and triage, release offers and the start step's board parent use `boardengine.DrivingBeam` over the board's project links.
  The prime dobby so drives a task only when the nearest self-driven beam above it is root,
  and still skips a self-driven beam and everything under it.
- **Landing.** A dobby now lands each root-driven beam it drives as it lands its own beam.
  `Deps.DrivenBeams` lists those beams, and `State.DrivenLands` keeps each one's landing episode.
  A beam's pawl run starts, reads and names the driving dobby (`lym beam start root` for the prime),
  and stopping it leaves the driving dobby running.
- **Start.** `lym beam start` refuses a root-driven beam, naming where its tasks are driven and `lym adopt <beam>`.
  `lym beam start --all` and the machine start step pass over root-driven beams.
- **Board output.** The rendered README heading of a beam project ends in `BEAM · root-driven` or `BEAM · self-driven`.
  `lym board list --text` shows the word in a column of its own, and `lym board get` prints it as `driven`.
  `boardcli`'s `get` output moved into `internal/boardcli/getoutput.go`.
- **Docs.** The glossary defines both terms under **beam**; `README.md` and `docs/overview.md` describe them.

## Design decisions

- A root-driven beam nested under a self-driven beam is driven by that beam, not by the prime.
  The driver is always the nearest self-driven worktree above, so a self-driven beam stays the boundary the prime skips.
- The root-driven mark is a field on the board task, carried into `OwnerEntry`.
  Only the owner setter writes it, and an owner takeover clears it.
- The beam's describer rewrites only its own beam's change description.
  A dobby counts landings into a root-driven beam it drives for the board tidy, never for its own description;
  `Deps.RunParent` names the beam each run landed into.

## Check by hand

- No dobby rewrites a root-driven beam's change description after its member tasks land
  (`internal/dobbyengine/describe.go`, `describes`).
  The description holds what was written when the beam was described last.
  The same change keeps a self-driven beam's describer from counting landings into a root-driven beam it drives.
- The diff does not touch the hub workspace builder.
  Confirm that the prime's VS Code workspace lists a newly created root-driven beam's worktree.
- When a root-driven beam's landing is interrupted and its driving dobby is live,
  the pawl run's notice says the dobby was restarted, though nothing was started (`internal/pawlengine/beamawait.go`).
- Create a beam with `lym beam create`, release a task under it, and confirm the prime's dobby starts and lands it,
  and that `lym board list --text`, `lym board get` and the README show `root-driven`.
- Run `lym adopt <beam>` from a second machine and confirm the beam turns self-driven,
  with its own orch and dobby there, and the prime's dobby stops driving its tasks.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

The door is one-way because the board gains the `root_driven` field and the dobby state gains `driven_lands`,
and beams created after the merge are recorded root-driven.
A revert reads those beams as self-driven, with no orch or dobby running until each is started.
