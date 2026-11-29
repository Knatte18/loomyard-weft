# Board README: start-order queue numbers and a Settings section

The board README showed `1` in the Queue column of a task three unlanded dependencies deep.
Its release place is right, since a released task keeps that place while it waits,
but a front number on a task that cannot start reads as if it starts next.
The README also showed only the hub-wide autonomy and pull-request defaults.
The window mode, `beam.max_runs`, the gate slots and the default profiles decide what an operator sees happen,
and none of them was on the page.

## What changes

**Queue column** (`internal/boardengine/render.go`).
A released task that no dependency holds is numbered in start order among its parent's such tasks.
A released task a dependency holds reads `after T4, T5`, naming what holds it, and its release place stays out of sight.
`lym board list` and the viewer page still carry the release place.

**Settings section** (`internal/boardengine/beammodes.go`, `internal/hubgeom/beammodes.go`).
The README's `Hub-wide default` line is replaced by a `## Settings` section after the prime-owner line:

- it names the machine the values were read on, since the machine and local layers differ per machine;
- its table has one row per open beam and one for the root, in the order their README sections stand;
  each row holds `beam.autonomy`, `beam.pull_request`, the window mode in force and `beam.max_runs`;
- the window cell is `beam.window_placement`, or the machine's `desktop.window_placement` with `(machine)` as its source
  where the beam key is `""`;
- a line under the table holds `gate.slots`, `board.default_recipe` and each recipe's default run profile.

Each cell follows the mode line's convention: bold when that worktree sets the value,
italic with its source when inherited.
A value that does not read is marked unread and costs only its own cell.
Before, a failed read of the root's settings dropped every mode line.
A beam whose worktree is on another machine reads `not read on this machine` in every cell.
`BeamModes` loses its `HubWide` field and gains `Machine`, `Hub`, and per-beam `WindowPlacement` and `MaxRuns`.

**Mode lines.**
A README section's mode line keeps only the beam's parent branch and pull request, so the root's section has none.
A board file's header line leads with the four settings, then the parent branch and pull request.

**Re-render on config writes** (`internal/configcli`).
A `lym config` write that succeeds re-renders the board when it may change a value the Settings section shows.
That covers `--set`, `--unset`, the editor and `lym config menu`, on any layer.
`hubgeom.BoardSettingKeys` names those keys.
A failed render only warns, and the config write stands.

The keys the section reads are now named constants:
`dobbyengine.MaxRunsKey`, `desktophook.WindowPlacementKey`, `gateslot.SlotsKey` and `boardengine.DefaultRecipeKey`.

## Design decisions

- Only the board files change their Queue column.
  The `queue` field of `lym board list` and the viewer page keep the release place, because other readers take it as the queue order.
- "Nothing holds" means no unmet dependency.
  Holds the board cannot see when it renders, such as a pause, `beam.max_runs` or another machine's ownership,
  do not take a task's number away.
- An editor save counts as a write of every key of its module,
  since the verb does not diff the file; it re-renders whenever that module holds a shown key.
- A hand edit of a config file, or one pulled from another machine, still waits for the next board write.
- A prime that does not resolve still drops the whole section, because none of its values can be read without it.
- Nested project sections inside a project file use the short mode line, like the README's sections.
  Each beam's own file header carries the full line.

## Tests

- `TestBeamModes` (`internal/hubgeom`) pins every value the reader returns over a real hub:
  - the root's own window mode;
  - a beam's `""` window placement reading as the machine's;
  - `beam.max_runs` read through each worktree's own stack;
  - the machine override of `gate.slots`;
  - the hub's default profiles and the machine name.
- `TestConfigWriteRerendersTheBoard` (`internal/configcli`) pins two cases:
  a machine-layer write of `desktop.window_placement` renders the README again,
  and a write of `desktop.window_wait_ms` leaves it unrendered.
- `TestRenderToDisk_ShowsTheInstalledBeamModes` becomes `TestRenderToDisk_ReadsTheInstalledBeamModes`.
  It keeps the checks that the render asks the reader for the open beams alone and still renders after a failed read.
  It drops the README line assertions, since that layout is read only by people.
  The commit records this with a `Loosened-Check` trailer.

## Merge danger

**Door:** two-way
**Blast radius:** board
