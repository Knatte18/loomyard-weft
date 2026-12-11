## Goal

Reflect friction notes of several runs in one dobby agent

Takes: D4 and D5 whole, the PATTERN background wording of the record's Constraints, and the docs on the split's work as a whole. From friction-handoff-close-window: the hub friction directory constant, its `runs/<slug>/` layout and lock, and the `internal/friction` copy function (source directory, destination run subdirectory, names to skip, rename callback) with its temp-name test. D4: a reflection step in internal/dobbyengine beside `tidyStep` (tidy.go), called from the tick in loop.go; it takes the hub friction lock without waiting, keeps the covered-notes record (starter worktree, covered note paths, attempt directory, report path, deadline, strand GUID) and the retry state (failed-attempt count, next start) beside `runs/` through `internal/state`, settles in the starter's own dobby as `settleTidy` does with `agentDeadline`'s usage-limit extension, stops the strand on a failed record update as `spawnTidy` does, clears a record whose starter worktree is gone or whose deadline passed more than 24 hours ago keeping every note, and stops its agent from `exitWorktreeGone` beside `keptTidy` and `keptDescribe`. The attempt directory under the dobby worktree's `.lym` beside the tidy's comes from new internal/hubgeom geometry fields, named in internal/lymdirs; the hub friction directory path reaches the engine through geometry too, and seam_enforcement_test.go's allowlist gains each new import. internal/beamcli wires the step with `runnerAgentShuttle` and the dobby worktree's `loom.friction.model`, `loom.friction.timeout_min` and the new `loom.friction.reflect_every` (internal/loomengine template.yaml and `FrictionConfig`, a positive integer, 5 by default). frictionengine gains the `runs/<slug>/` scan returning each note with its slug (skipping temp names), which the count, the covered-notes list and the prompt's grouped note list all read; its spec drops the single-run fields (row name, task slug) and starts with `agentconfig.RoleFriction`, its parent directive naming the nearest live orch as the board tidy's does. D5: contracts/stencils/friction/friction-template-reflection.md groups notes by slug, gives each issue a provenance line naming every slug and note file, keeps the tent board-note path `tent-github-writes` landed, and quotes from the notes in place of evidence from a run directory. pattern/PATTERN-run-records.md says no friction note is deleted before a reflection covers it and names the `internal/friction` copy function as the writer of the hub copies and the attempt copies; pattern/PATTERN-lym-files.md lists the hub friction directory, its record and retry state, and the attempt directories among `.lym` caches. docs/overview.md's frictionengine line and reflection paragraphs describe the hub-level reflection.
Delivers: One dobby agent per hub and machine reflecting the handed-on notes of at least `loom.friction.reflect_every` runs, filing each distinct lym problem once, deleting only the covered notes after its report, and backing off after a failed attempt; the reworded stencil, PATTERN backgrounds and overview.
Exports: frictionengine's `runs/<slug>/` scan: production caller the dobby reflection step in this part. `loom.friction.reflect_every` and its `FrictionConfig` field: read by beamcli's dobby wiring in this part. The new geometry fields and lymdirs names: read by the dobby reflection step in this part. The dobby step's Deps fields: wired by beamcli in this part.

## Scope

The part changes these packages:

- internal/dobbyengine (about 750 changed lines)
- internal/beamcli (about 100 changed lines)
- internal/frictionengine (about 270 changed lines)
- internal/loomengine (about 55 changed lines)
- internal/hubgeom (about 25 changed lines)
- internal/lymdirs (about 5 changed lines)
- contracts/stencils/friction (about 60 changed lines)
- pattern (about 15 changed lines)
- docs (about 20 changed lines)

## Decisions

### D4 — The dobby's reflection step

Every dobby on the machine runs a reflection step on each tick, beside the board-tidy step.
The step takes the hub friction directory's lock without waiting; a dobby that does not get it skips the step for that tick.
The lock covers reading and writing the record and the retry state, copying and deleting notes, and stopping a settled strand;
the step releases it before it starts an agent, and the record alone keeps a hub to at most one reflection in flight per machine.

The record names the worktree of the dobby that started the reflection, the starter, whose shuttle runner alone finds the agent's run and whose `.lym` holds the attempt directory and report.
A dobby whose worktree is not the one the record names never stops, extends or clears that reflection while that worktree exists: it skips the step for the tick and releases the lock.
When the named worktree is gone, or the record's deadline passed more than 24 hours ago, any dobby clears the record and keeps every note;
the second case frees the machine's reflection when the starter's dobby stays down while its worktree stands.
A beam dobby that exits because its worktree is gone also stops the reflection agent it started, through `exitWorktreeGone` (`internal/dobbyengine/loop.go`), as it does the tidy and describer agents.
That stop goes through the prime's shuttle runner, and whether it reaches a beam's strand is unverified: the tidy and describer agents share that limit.

Under the lock:

- With a reflection in flight in the covered-notes record, the starter's own dobby settles it, whatever the model setting reads.
  When the report file exists, it stops the agent's strand and deletes every covered note in the hub directory.
  It also deletes each run subdirectory left with no entry or holding only temp-named files, and every older attempt directory.
  It then clears the record, resets the retry state and logs a dobby line naming the report.
  When the record's deadline, moved later by the agent's usage-limit waits as the board tidy's is, has passed, it stops the strand and clears the record, leaving every note for the next reflection.
  It then counts a failed attempt in the retry state.
  A record that names no strand, left by a crash between the start and the strand's write, settles the same way:
  its report settles it, its passed deadline clears it, and otherwise it waits.
- With none in flight, the dobby worktree's `loom.friction.model` set and the retry state's next start passed, it counts the run subdirectories holding notes.
  At `loom.friction.reflect_every` or more it copies the notes present into a fresh attempt directory under the dobby worktree's own `.lym`, beside the board tidy's.
  The copy is made by D2's `internal/friction` copy function, which the dobby step calls once per slug the scan found.
  Each call copies from the slug's run subdirectory in the hub directory into the attempt directory's run subdirectory for that slug.
  It passes no names to skip and no rename callback, and each note goes under a temp name and is renamed into place.
  The attempt directory keeps the `runs/<slug>/` layout, so the agent learns each note's slug from its path.
  It writes the record naming its own worktree, each covered note by its path in the hub directory, the attempt directory, the report path in the attempt directory and the deadline, then releases the lock.
  It then starts one agent over the attempt directory's copies and adds the strand's GUID to the record;
  if that update fails, it stops the strand, as `spawnTidy` does when its record write fails.
  A record that cannot be written starts no agent.
- A note that reached the hub directory after the record was written is not in it, and stays for the next reflection.

The retry state holds a failed-attempt count and a next-start time, beside the record, read and rewritten through `internal/state`.
After a failed attempt the next reflection waits `loom.friction.timeout_min`, doubled on each further failed attempt up to 24 hours, and a report resets both.
The dobby line of a failed attempt names it and the next start.

The agent reads and writes only inside the dobby's own worktree, as the board tidy does, so a tented agent's worktree grant covers it.
The model is the dobby worktree's `loom.friction.model`, the timeout its `loom.friction.timeout_min`; the dobby that takes the lock decides the reflection by its own settings.
`loom.friction.reflect_every` is a new key in loom's template, a positive integer, 5 by default.
The agent starts through the dobby's agent shuttle with `agentconfig.RoleFriction`, in a window of its own that lasts at most `loom.friction.timeout_min` plus usage-limit waits; its parent directive names the nearest live orch, as the board tidy's does, and the step posts nothing to the orch.
The single-run spec fields, the row name and the task slug, go.
The record is Go-written JSON read and rewritten through `internal/state`.
`frictionengine` keeps the prompt and the spec, and gains a scan of the `runs/<slug>/` layout that returns each note with its slug;
the step's count of run subdirectories holding notes, the covered-notes list and the prompt's grouped note list all read that scan.
The dobby drives the start and settle.

Bound: the step deletes only files the record names in the hub directory, run subdirectories left empty or holding only temp-named files, and its own attempt directories.
A dobby re-exec or crash mid-reflection leaves the record, and the starter's own dobby settles it on a later tick;
once the starter's worktree is gone, or its deadline passed more than 24 hours ago, any dobby on the machine clears it and keeps every note.
A record cleared that way, or one that names no strand, stops no agent, so an agent still in a usage-limit wait runs until its shuttle timeout and may overlap the next reflection once.
Each failed attempt, one that timed out or whose filing failed and left no report, may file again what it filed before it failed, as a timed-out reflection can today;
the retry backoff bounds how often.

Rationale: one agent over several runs' notes files a friction seen in several runs once; a count trigger batches the way the board tidy does, and the covered-notes record keeps today's crash-safe settle.
One reflection window per hub and machine replaces one reflection per run inside the run's own window, which held the run's window open.

### D5 — The reflection prompt covers several runs

The reflection stencil reads notes grouped by run slug, its note list being D4's scan with one heading per slug, and gives each issue a provenance line naming every slug and note file it came from, in place of the single task slug.
Its instruction to attach evidence from a run directory goes, since the run directories are deleted before the reflection runs; it quotes from the notes instead.
The rewording builds on the stencil as `tent-github-writes` lands it: a tented agent files through a board note when `lym selfreport create` refuses, and its report counts as a clean report.

Rationale: the run directories a note names are gone with the task worktree.

## Constraints

- `Friction-Reflect`'s name and engine name stay, per D1; tests and the timing-span map that name it keep it.
- `PATTERN-run-records`' friction capture rule says no note is archived before a reflection covers it.
  The design archives nothing and deletes a note only after a reflection covered it, so the rule's background is reworded to say no note is deleted before a reflection covers it.
  The background also names the `internal/friction` function of D2 as the writer of the hub directory's copies and of the dobby's attempt-directory copies,
  so the overview line's one writer, `internal/friction`, is unchanged.
- `PATTERN-leaf-packages`: `internal/friction` imports only the standard library, `internal/logger`, `internal/stencil` and `internal/stencilstore`, which `internal/friction/leaf_enforcement_test.go` enforces.
  D2's copy function stays inside that set, so the hub friction lock stays in its callers, `battenshed`'s `Land` and the dobby step, never in `internal/friction`;
  `Land` alone polls for it, and the dobby step takes it without waiting.
- `PATTERN-lym-files` lists every run-related cache under `.lym` in its background; the hub friction directory, its record and the dobby's attempt directories join that list, per D3 and D4.
- `PATTERN-cwd-resolution`: `battenshed` stays told-geometry; the caller hands `Land` the friction and hub directory paths.

## Auto-mode assumptions

- The batch size default of 5 matches `beam.board_tidy_every`; no figure from the operator.
- `Close-Window` is on by default, because the window's overlap is the entry's seen fault.

## Open risks

- A dobby whose `loom.friction.model` is empty while a pair's is set leaves that pair's handed-on notes in the directory until the model is set.
- A machine whose dobbies are all down keeps its notes until one comes up.
- A beam whose worktree is removed may leave its reflection agent running:
  `exitWorktreeGone`'s stop through the prime's runner may not reach it, and whether the beam's teardown ends its reed session is unverified.
  The agent's attempt directory goes with the worktree, so it writes no report, and the record is cleared with every note kept.
- A starter dobby that stays down while its worktree stands holds the machine's reflection until its record's deadline has passed by 24 hours.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - spec-test-dropped-assertions (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier 0 `dobbyengine` test of the reflection step: below the threshold nothing starts; at it one agent starts over copies in an attempt directory; two dobbies sharing the directory start one; a report stops the strand and deletes only the covered notes, leaving a note that arrived later; a deadline stops the strand, keeps every note and delays the next start; an empty model starts nothing and still settles one in flight; a dobby that is not the starter, with the starter's worktree present, leaves the record alone (D3, D4).
- Review: the reflection stencil groups notes by slug, names every slug in the provenance line, keeps the tent board-note path, and no longer asks for evidence from a run directory (D5).
- Review: `pattern/PATTERN-run-records.md` says no friction note is deleted before a reflection covers it, and `pattern/PATTERN-lym-files.md` lists the hub friction directory and the attempt directories among `.lym` caches (D3, D4).
