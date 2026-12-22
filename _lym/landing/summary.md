# Cut the ly:board skill to commands and move its rules to the specs

The `ly:board` skill is loaded in full by every session that keeps the board.
It mixed commands with policy, which `internal/heddleengine/placement-rules.md` keeps out of skill bodies, and rare error detail.
It now holds the entry kinds, handles and labels in short, one example per common verb,
and pointers to `lym board <verb> --help`, `lym board policy`, `lym board entry-types` and `lym board intake rules`.

`lym board` behaves as before; only texts and `--help` change.

## Design decisions

- `lym board entry-types` now also holds the path and wait rules: `touches`, when two tasks overlap, and when to chain them.
  The triage spec and the draft-offer stencil point there in place of defining overlap.
- The chaining rule covers overlapping tasks that wait on the same entry,
  and a role's own instructions decide where they say which waits to set or leave out.
- `lym board policy notes` now also holds what any entry's labels, waits and body hold, tasks included.
- `board-policy` stays a separate skill.
  The intake agent loads `ly:board` without it, and its prompt names `lym board policy notes` and `lym board intake rules`.
  The default `agent` role reaches the moved rules through the skill's pointers.

## Where each removed rule stands now

Moved or now stated elsewhere:

- Module labels on every entry, waits in `depends_on` and never in prose, markdown body layout: `board-policy-notes-spec.md`.
- `touches`, overlap, chaining and checking the other waiting tasks; what a `motif` task does: `board-entry-types-spec.md`.
- A note waits for the operator's decision before it is built: `board-policy-operator-word-spec.md`.
- Merging suitable notes into one task, `motif_reason`, hand-written `run_settings` versus `profile`,
  a Sketch running only as its raddle task: `board-entry-types-spec.md`.
- A run never rewrites its own entry: `loom-fragment-run-limits.md`.
  A task documents what it built in the repository: `darn-fragment-docs-and-commits.md`.
- The landing notice and how to turn it on: the orch role; the per-task `beam.land_notice` key: `upsert --help`.
- How `list --text` shows the prime as the `P0` row: the `--text` flag's help and `internal/boardcli/doc.go`.
- That `done` comes from a landing: `prune --help`. That a wait on a note ends when it lands or is removed,
  or for a `user` note is closed done: `set-deps --help`.
- The fast lane's place in the queue: `queue --help`. The built-in types: `labels --help`.
- Intake behaviour: `lym board intake rules`, each intake verb's `--help` and the intake agent's prompt.

Deleted from the skill because the command already says it:

- In `--help`: `depends_on` through a promote, Sketch promotion and raddle's no-`depends_on`, the `beam` and `lane` fields,
  `recipe`, `profile` and `priority` keys, merge carrying issues, rename and its half-done repairs,
  `list`, `find`, `get`, `queue`, `prune` and `deps audit` details.
- In a refusal: who may set or lift `parked`, order the queue, or create or promote a task from a task session;
  unknown labels; held entries and filing the finding as a note; owners and `lym adopt`; `--record` and `--record-file` cases.
- In a warning or notice: stale decision records, steps a run is refused, and chaining or adding `touches` to sibling tasks.
- In the import note: files under `.lym/` are deleted with their worktree.

Deleted as description no session acts on:
how handle numbers are chosen, how the README lays out waits, the status format of a running implementer,
and that the prime's `beam.yaml` turns the landing notice on.

## To check by hand

- Width of the overlap chaining rule, `contracts/specs/board-entry-types-spec.md`, `## Paths and waits`:
  it covers only overlapping tasks that wait on the same entry.
- `set-deps --help` on a note of type `user`, `internal/boardcli/cli.go`: it says closing the note done meets the wait.
- The handle rule for `upsert` and `merge`, `plugins/ly/skills/board/SKILL.md`, `## Entries`:
  it says `upsert`, and `merge`'s `upsert` and `remove_slugs`, take slugs.
- The skill's pointers to moved rules, `plugins/ly/skills/board/SKILL.md`, the list under its opening:
  it names the go-ahead rule and the path and wait rules.
- The line-count limit for `internal/boardcli/cli.go` is lowered in `cmd/lym/filelength_test.go`.
  Run `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` to confirm the two agree.

## Merge danger

**Door:** two-way
**Blast radius:** board
