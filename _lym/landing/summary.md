# Hub-wide cap on runs in flight: beam.hub_max_runs beside beam.max_runs

`beam.max_runs` is worktree-wide: each dobby counts only the runs it drives itself.
Three beams at 8 each can therefore drive 24 runs on one machine, while the gate slots those runs compete for are shared by the whole machine.
This change adds `beam.hub_max_runs`, which caps the runs that the dobbies of the prime and every beam drive at once on this machine.
Every dobby checks it before a start, beside its own `beam.max_runs`.

## What changes

- **The key.** `beam.yaml` gains `hub_max_runs`, template default `8`.
  A negative value is refused like the other counts, and `0` starts nothing in any worktree.
  Only the value the prime's config stack resolves applies (hub, machine and prime layers), so all dobbies read the same cap.
  A beam's own layer cannot change it; the template comment says so.
- **The start step** (`internal/dobbyengine/starts.go`).
  Before a start goes ahead, the step reads the new `Deps.HubSlots` seam once per tick.
  The seam returns the cap and the runs the hub's other dobbies drive.
  A start is held while those runs plus this dobby's own runs in flight fill the cap.
  The first held start of an episode logs `hold starts: N runs in flight across the hub, at beam.hub_max_runs M`,
  and the first start let through afterwards logs the resume.
  A nil seam caps nothing beyond `beam.max_runs`.
  An open front task starts past both caps, as it already did past `beam.max_runs`.
- **The hub-wide count** (`battencli.HubSlots`).
  It counts the prime's batten runs whose parent is not the asking dobby's worktree, under the same slot rule a dobby applies to its own runs.
  A run is left out when its board entry is done or gone, when it is a pawl run without its landing hold, or when the board reads another machine as its owner.
  The run listing that `dobbyParentRuns` used is now `battenRunsWhere`, which takes a filter on the parent.
- **The view and status lines.** `dobbyengine.View` carries `hub_max_runs`, and a waiting task carries `at_hub_max_runs` when the hub cap holds it back.
  `Ready()` accounts for the new field.
  The dobby header in `lym beam status` and the beam window shows `beam.hub_max_runs` next to `beam.max_runs`, and a task the hub cap holds says so.
- **The board README.** The Settings section's hub line shows `Hub max runs` next to `Gate slots`.
  The value is read through the prime's stack, and `beam.hub_max_runs` joins the keys whose write refreshes the board files.

## Design decisions

- **Read from the prime's stack, not each worktree's.** A per-worktree read would let two beams disagree about a cap that only means anything when every dobby shares it.
- **Counted per machine.** Runs another machine owns are left out, as the gate slots the cap protects are per machine too.
- **No lock across dobbies.** Two dobbies that start in the same instant can each take the last free slot, so the cap can be exceeded by at most one start per dobby.
  A cross-process start lock would make every dobby's start wait on every other's.
  The package doc states this bound.
- **The hub read is lazy.** A tick with nothing ready to start never reads the other dobbies' runs.
- **The README shows the cap on the hub line under the Settings table, not as a per-row column.**
  It is one value for the whole hub, and the hub line is where the table's other hub-wide settings already stand.

## Tests

- `TestStartReady_HubMaxRuns`: the other runs leave room for fewer starts than `beam.max_runs`, and the hold line is logged.
  Further rows: own runs count toward the cap, a full hub or a cap of `0` starts nothing, and an open front task starts past a full hub.
- `TestBuildView`: a new row in which the hub cap holds a task back while `beam.max_runs` still has room.
- `TestHubSlots` (integration): another dobby's run counts.
  The asking dobby's own run, a done or removed entry, and a run another machine owns are left out.
  The prime's own layer sets the cap.
- `TestBeamModes`: the hub's max runs is read from the hub layer, and a beam's own `hub_max_runs` is ignored.
- `TestLoadConfig`: the template default, and a refused negative value.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
