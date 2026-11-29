# Board README: start-order queue numbers and a Settings section

The board README showed `1` in the Queue column of a task waiting on three unlanded dependencies.
Its release place is right, since a released task keeps that place while it waits,
but a front number on a task that cannot start reads as if it starts next.
The README also showed autonomy and the pull-request setting only as a hub-wide default line
and as mode lines scattered over its sections.
The window mode, `beam.max_runs`, the gate slots and the default run profiles also decide what an operator sees happen,
and none of them was on the page.

## What changes

**Queue column** (`internal/boardengine/render.go`).
A released task that neither a pending dependency nor an open front task holds is numbered in start order,
counted within its parent.
A held one reads `after` and the handles of what holds it, such as `after T4, T5`,
and its release place stays out of sight.
An open front task with no start place of its own (running, held or not yet released)
holds its parent's other released tasks.
`lym board list` and the viewer page still carry the release place.

**Settings section** (`internal/boardengine/beammodes.go`, `internal/hubgeom/beammodes.go`).
A `## Settings` section replaces the README's `Hub-wide default` line:

- it names the machine the values were read on, since the machine and local layers differ per machine;
- its table has a row for each open beam and for the root, in the order their README sections stand,
  holding `beam.autonomy`, `beam.pull_request`, the window mode in force and `beam.max_runs`;
- where `beam.window_placement` is `""`, the window cell shows `desktop.window_placement`, with `machine` as its source;
- a line under the table holds `gate.slots`, `board.default_recipe` and each recipe's default run profile.

A table cell is bold when that worktree sets the value and italic with its source when inherited.
A value that does not read is marked `not read` and costs only its own cell.
Max runs is the exception: it loads the worktree's whole `beam.yaml`, so a value that load refuses marks it unread too.
A beam's origin or landing record that does not read leaves out its parent branch or pull request alone.
Before, a failed read of the root's settings dropped every mode line.
A beam whose worktree is on another machine reads `not read on this machine` in every cell.
`BeamModes` loses its `HubWide` field and gains `Machine`, `Hub`, and per-beam `WindowPlacement` and `MaxRuns`.

**Mode lines.**
A project section's mode line, in the README and in project files alike,
keeps only the beam's parent branch and pull request, so the root's section has none.
Autonomy and the pull-request setting leave those lines:
they are in the README's table and in the header line of the root's or a beam's own board file,
which leads with the four settings.
A beam nested in another project's file no longer shows them there.

**Re-render on config writes** (`internal/configcli`).
A successful `lym config` write re-renders the board when it may change a value the Settings section shows.
That covers `--set`, `--unset`, the editor and `lym config menu`, on any layer.
A `lym config reconcile` apply re-renders once when it rewrote a file of a module that holds a shown key.
`hubgeom.BoardSettingKeys` names the shown keys.
A re-render takes the board write lock and starts the board's background push.
A failed render only warns, and the config write stands.

## Design decisions

- Only the board files change their Queue column.
  The `queue` field of `lym board list` and the viewer page keep the release place,
  because other readers take it as the queue order.
- A dependency the board no longer holds counts as met, as a start counts it.
  The After column still lists it by slug.
- A pause, `beam.max_runs` and another machine's ownership do not take a task's number away.
  The adopt hold and a refused start do not either; see the first item under "To check by hand".
- An editor save counts as a write of every key of its module, since the verb does not diff the file.
- A hand edit of a config file, or one pulled from another machine, still waits for the next board write.
- A prime that does not resolve still drops the whole section, because none of its values can be read without it.

## Tests

- `TestBeamModes` pins the values the reader returns over a real hub,
  and `TestBeamModes_AFailedReadCostsItsOwnValue` pins that a broken source costs only what it feeds.
- `TestConfigWriteRerendersTheBoard` pins which `--set` and `--unset` writes render the README again.
- `TestRenderToDisk_ShowsTheInstalledBeamModes` becomes `TestRenderToDisk_ReadsTheInstalledBeamModes`.
  It still checks that the render asks the reader for the open beams alone and survives a failed read.
  It drops the line assertions for the README and the project files, since that layout is read only by people,
  and with them the check that a failed read renders no mode line.
- No test covers the Queue column's start-order numbers or its `after` cells,
  the rendered Settings table and the line under it, or the mode lines.

## To check by hand

- An adopt hold or a refused start does not take a task's queue number away.
  `startOrder` (`internal/boardengine/render.go`) counts pending dependencies and an open front task,
  while `heldByEntry` (`internal/dobbyengine/starts.go`) also counts those two,
  so such a task can show a number although it does not start.
- Render a board with a held task, an open front task and an open beam,
  and read the Queue column, the Settings section and the mode lines.
- The warning for an unread beam setting, in `readBeamSetting` (`internal/hubgeom/beammodes.go`),
  should name its key in full as `beam.<key>`.
  The code passes it through `configengine.KeyName`, and no test asserts it.
- No test drives the re-render after `lym config reconcile` or after a `lym config menu` save.
- A hub-wide `--set` or reconcile whose commit or push fails after the file is written
  returns an error and skips the re-render, so the README keeps the old value until the next board write.
- No test covers a beam whose origin record does not read or whose worktree does not resolve.

## Merge danger

**Door:** one-way
**Blast radius:** hub

A config write that may change a shown value now renders and pushes the board,
and a revert does not take back what was pushed.
