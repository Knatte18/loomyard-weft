# Reflect friction notes of several runs in one dobby agent

`dobby-friction-reflection` · Task · enhancement, dobby, friction, loom, cwd, stencil, pattern, docs

Decision record: [Sketch](decision-dobby-friction-reflection.md)

Depends on: [`friction-reflect-stub`](design-friction-reflect-stub.md), [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md), [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md)

Filed from the Sketch `close-window-after-run-shed`.

Takes: D4 and D5 whole, the PATTERN background wording of the record's Constraints, and the docs on the split's work as a whole. From friction-handoff-close-window: the hub friction directory constant, its `runs/<slug>/` layout and lock, and the `internal/friction` copy function (source directory, destination run subdirectory, names to skip, rename callback) with its temp-name test. D4: a reflection step in internal/dobbyengine beside `tidyStep` (tidy.go), called from the tick in loop.go; it takes the hub friction lock without waiting, keeps the covered-notes record (starter worktree, covered note paths, attempt directory, report path, deadline, strand GUID) and the retry state (failed-attempt count, next start) beside `runs/` through `internal/state`, settles in the starter's own dobby as `settleTidy` does with `agentDeadline`'s usage-limit extension, stops the strand on a failed record update as `spawnTidy` does, clears a record whose starter worktree is gone or whose deadline passed more than 24 hours ago keeping every note, and stops its agent from `exitWorktreeGone` beside `keptTidy` and `keptDescribe`. The attempt directory under the dobby worktree's `.lym` beside the tidy's comes from new internal/hubgeom geometry fields, named in internal/lymdirs; the hub friction directory path reaches the engine through geometry too, and seam_enforcement_test.go's allowlist gains each new import. internal/beamcli wires the step with `runnerAgentShuttle` and the dobby worktree's `loom.friction.model`, `loom.friction.timeout_min` and the new `loom.friction.reflect_every` (internal/loomengine template.yaml and `FrictionConfig`, a positive integer, 5 by default). frictionengine gains the `runs/<slug>/` scan returning each note with its slug (skipping temp names), which the count, the covered-notes list and the prompt's grouped note list all read; its spec drops the single-run fields (row name, task slug) and starts with `agentconfig.RoleFriction`, its parent directive naming the nearest live orch as the board tidy's does. D5: contracts/stencils/friction/friction-template-reflection.md groups notes by slug, gives each issue a provenance line naming every slug and note file, keeps the tent board-note path `tent-github-writes` landed, and quotes from the notes in place of evidence from a run directory. pattern/PATTERN-run-records.md says no friction note is deleted before a reflection covers it and names the `internal/friction` copy function as the writer of the hub copies and the attempt copies; pattern/PATTERN-lym-files.md lists the hub friction directory, its record and retry state, and the attempt directories among `.lym` caches. docs/overview.md's frictionengine line and reflection paragraphs describe the hub-level reflection.
Delivers: One dobby agent per hub and machine reflecting the handed-on notes of at least `loom.friction.reflect_every` runs, filing each distinct lym problem once, deleting only the covered notes after its report, and backing off after a failed attempt; the reworded stencil, PATTERN backgrounds and overview.
Exports: frictionengine's `runs/<slug>/` scan: production caller the dobby reflection step in this part. `loom.friction.reflect_every` and its `FrictionConfig` field: read by beamcli's dobby wiring in this part. The new geometry fields and lymdirs names: read by the dobby reflection step in this part. The dobby step's Deps fields: wired by beamcli in this part.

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
