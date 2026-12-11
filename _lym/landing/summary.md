# Reflect the handed-on friction notes of several runs in one dobby agent

Each run's `Land` already copies its friction notes into the hub friction directory, one `runs/<slug>/` directory per run, and nothing has read them since loom's `Friction-Reflect` row became a stub.
This change adds the reader: a dobby step that starts one reflection agent over the notes of several runs, so a problem many runs met is filed once.

## What changes

- **`internal/dobbyengine`** gains `frictionReflectStep` (`reflect.go`), called from the tick beside `tidyStep`.
  It takes the hub friction lock without waiting and skips the tick when another dobby holds it.
  With no reflection in flight, it starts one when the dobby worktree's `loom.friction.model` is set, the retry state's next start has passed, and at least `loom.friction.reflect_every` run directories hold notes.
  It copies the notes with `friction.CopyNotes`, once per slug, into a fresh attempt directory under its own `.lym/beam/friction-reflect/`, keeping the `runs/<slug>/` layout.
  It writes the covered-notes record (starter worktree, note paths, attempt directory, report, deadline), releases the lock, starts the agent and adds the strand to the record.
  A failed record update stops the strand again.
- Only the starter's own dobby settles the reflection, whatever its model setting.
  A report stops the strand and deletes only the covered notes, the run directories left empty or with temp names only, and older attempt directories.
  It then clears the record and resets the retry state.
  A passed deadline, moved later by usage-limit waits as the board tidy's is, stops the strand, keeps every note and counts a failed attempt.
  The next start then waits `loom.friction.timeout_min`, doubled per further failure up to a day.
- Any other dobby leaves the record alone while the starter's worktree stands.
  It clears the record, keeping every note, once that worktree is gone or the deadline passed a day ago.
  `exitWorktreeGone` also stops the reflection agent a beam dobby started.
- The record and retry state are Go-written JSON beside the runs directory, read and rewritten through `internal/state`.
  Their paths and the attempt directory reach the engine as new `Geometry` fields that `hubgeom.DobbyGeometry` fills from new `lymdirs` names.
- **`internal/frictionengine`** drops the single-run `Deps`/`Shuttle` seam, the row name and the task slug.
  It gains `ScanRuns`, which returns each note with its slug.
  The step's run count, the record's note list and the prompt's grouped list all read that scan.
  `ReflectionPrompt` and `ReflectionSpec` (config role `friction`, coordinator segment) replace `RenderReflectionPrompt` and `buildReflectionSpec`.
  `friction.NoteExtension` is exported so the scan and `CopyNotes` agree on what a note is.
- **`loom.friction.reflect_every`** is a new loom key, a positive integer, 5 by default.
  `beamcli` wires the step with `runnerAgentShuttle` over the dobby worktree and reads its `loom.friction` settings at each step.
- The reflection stencil reads notes grouped by slug and merges a problem across runs.
  Each issue ends with a provenance line naming every `<slug>/<note file>`.
  It quotes from the notes in place of evidence from a run directory, which is gone by the time the agent runs.
  The tented board-note path stays.
- `pattern/PATTERN-run-records.md` now says no note is deleted before a reflection covers it, and names `CopyNotes` as the writer of both the hub copies and the attempt copies.
  `pattern/PATTERN-lym-files.md` lists the record, retry state and attempt directories among `.lym` caches.
  The dobby package doc and `docs/overview.md` describe the hub-level reflection.

## Design decisions

- The step runs only on ticks that schedule, inside the same hold as the tidy and description steps, so an anchor change or adopt hold also holds it.
- An agent start that fails leaves the record with no strand rather than clearing it under a second lock take.
  Its deadline then settles it as a failed attempt, which the backoff bounds.
- The attempt directory's runs subdirectory takes the base name of the hub's runs directory, so the engine mirrors the layout without naming it.

## Tests

`TestFrictionReflectStep` (`internal/dobbyengine/reflect_test.go`) drives dobbies over a shared temp hub friction directory and a fake shuttle.
It covers each acceptance case:
- below the threshold nothing starts, and at it one agent starts over copies;
- two dobbies start one, and the non-starter leaves the record while the starter's worktree stands;
- a report stops the strand and deletes only the covered notes, keeping a later note;
- a deadline keeps every note and delays the next start, doubling after a second failure;
- an empty model starts nothing but still settles a reflection in flight;
- a gone or stale starter's record is cleared with every note kept.

`frictionengine`'s spec test covers the grouped prompt, the spec and the scan.
The shuttle parity producer list names `ReflectionSpec`.

## Check by hand

- `contracts/stencils/friction/friction-template-reflection.md`: confirm the provenance and quote-from-notes wording reads right to an agent with several runs' notes.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
