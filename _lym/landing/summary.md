# Reflect friction notes of several runs in one dobby agent

Friction notes handed on by finished runs are now reflected in one agent per hub and machine, started by a dobby, instead of one reflection per run inside the run's own window.
One agent over several runs' notes files a friction seen in several runs once, and the run's window no longer stays open for the reflection.

## What changes

- `internal/dobbyengine` gains a friction reflection step, `frictionReflectStep` in `reflect.go`, called from the tick beside the tidy step.
  It takes the hub friction directory's lock without waiting; a dobby that does not get it skips the step for that tick.
- With no reflection in flight, a dobby whose `loom.friction.model` is set and whose retry state's next start has passed counts the `runs/<slug>/` subdirectories holding notes.
  At `loom.friction.reflect_every` or more, it copies the notes present into a fresh attempt directory under its own `.lym`, with the `internal/friction` copy function once per slug.
  It writes the covered-notes record, releases the lock, then starts one agent over the copies and adds the strand's GUID to the record.
  If that update fails, it stops the strand, as `spawnTidy` does.
  A record that cannot be written starts no agent.
- The covered-notes record names the starter's worktree, each covered note by its hub path, the attempt directory, the report path, the deadline and the strand GUID.
  The retry state holds a failed-attempt count and a next-start time.
  Both are Go-written JSON beside `runs/`, read and rewritten through `internal/state`.
- Only the starter's own dobby settles a reflection in flight, whatever its model setting reads.
  When the report file exists, it stops the strand and deletes every covered note, each run subdirectory left empty or holding only temp-named files, and every older attempt directory.
  It then clears the record, resets the retry state and logs a line naming the report.
  When the deadline has passed, moved later by the agent's usage-limit waits as the tidy's is, it stops the strand, clears the record and keeps every note.
  It then counts a failed attempt.
  A note that reached the hub directory after the record was written is not covered and stays for the next reflection.
- After a failed attempt the next reflection waits `loom.friction.timeout_min`, doubled for each further failure up to 24 hours; a report resets both.
- A dobby that is not the starter leaves the reflection alone while the starter's worktree exists.
  When that worktree is gone, or the record's deadline passed more than 24 hours ago, any dobby clears the record and keeps every note.
- A beam dobby that exits because its worktree is gone also stops the reflection agent it last saw, through `exitWorktreeGone`.
- `internal/loomengine` gains `loom.friction.reflect_every`, a positive integer, 5 by default, and its `FrictionConfig` field.
  The template comments for `model` and `timeout_min` now describe their dobby-side meaning.
- `internal/hubgeom` and `internal/lymdirs` carry the new geometry: the hub friction directory path and the attempt directory under the dobby worktree's `.lym`.
  `internal/beamcli` wires the step with the dobby worktree's `loom.friction.*` settings.
  `internal/dobbyengine/seam_enforcement_test.go` allows each new import.
- `internal/frictionengine` gains the `runs/<slug>/` scan that returns each note with its slug and skips temp names.
  The count, the covered-notes list and the prompt's grouped note list all read it.
  The spec drops the single-run fields, the row name and the task slug, and starts with `agentconfig.RoleFriction`.
  The agent's parent directive names the nearest live parent session, as the tidy agent's does.
  The in-package `Shuttle` and `Deps` types go, since the dobby step now builds the run.
- The reflection stencil groups notes by slug and gives each issue a provenance line naming every slug and note file.
  It quotes from the notes instead of attaching evidence from a run directory, since those directories are gone by then.
  The tent path that files through a board note when `selfreport create` refuses is unchanged.
- `PATTERN-run-records` now says no friction note is deleted before a reflection covers it, and names the `internal/friction` copy function as the writer of the hub copies and the attempt copies.
  `PATTERN-lym-files` lists the hub friction directory, its record and retry state, and the attempt directories among the `.lym` caches.
  `docs/overview.md` describes the hub-level reflection.
- Three `cmd/lym/testonlycode_linux_test.go` allowlist entries for `frictionengine` functions go, since they now have a production caller.

## Design decisions

- The lock covers the record, the retry state, copying, deleting and stopping a settled strand, and is released before an agent starts.
  The record alone keeps a hub to one reflection in flight per machine.
- The agent reads and writes only inside the dobby's own worktree, so a tented agent's worktree grant covers it.
- The step deletes only files the record names, run subdirectories left empty or holding only temp-named files, and its own attempt directories.
- A record cleared because the starter's worktree is gone, or because its deadline passed long ago, or one that names no strand, stops no agent.
  An agent still in a usage-limit wait then runs until its shuttle timeout and may overlap the next reflection once.
- A failed attempt, one that timed out or whose filing failed and left no report, may file again what it filed before; the backoff bounds how often.
- `Friction-Reflect` and its engine name stay.

## To check by hand

- `internal/frictionengine/spec_test.go` dropped assertions when the single-run fields went; a reviewer should check that each assertion the old tests made on the spec still has an equivalent.
- `exitWorktreeGone` stops the reflection agent through the prime's shuttle runner.
  Whether that reaches a beam's strand is unverified, as it is for the tidy and describer agents.
  A beam whose worktree is removed may leave its agent running; the attempt directory goes with the worktree, so it writes no report, and the record is cleared with every note kept.
- A dobby whose `loom.friction.model` is empty while a pair's is set leaves that pair's handed-on notes in the directory until the model is set.
  A machine whose dobbies are all down keeps its notes until one comes up.
  A starter dobby that stays down while its worktree stands holds the machine's reflection until its record's deadline has passed by 24 hours.
- No integration run against a live agent was made; the step's tests use fakes for the shuttle.

## Merge danger

**Door:** one-way
**Blast radius:** friction

The blast radius is one word, so it names the feature, which spans more than one package:
`internal/dobbyengine` and `internal/beamcli` run it, and `internal/loomengine` carries its new `loom.friction.reflect_every` key.
`internal/frictionengine` loses its exported `Shuttle` and `Deps` types and changes its spec and prompt API, and `internal/friction/copy.go` exports `NoteExtension`.
`internal/shuttleparity` and `internal/testkit/shedfake` follow those changes.
