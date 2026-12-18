# Chain board tasks on the paths they touch, not on a shared label

Two open tasks used to count as overlapping whenever they shared a module label such as `dobby` or `gate`.
The board's sibling notice, the waits the release offers propose and the waits a triage line proposes all worked that way.
A label covers many packages, so tasks that change different files ended up chained behind each other and waited in long chains.

Each task now records the paths it is expected to change, and two tasks overlap only where those paths meet.

## What changes

- **`touches` field.** A task or note can carry `touches`: repository-relative directories or files its change is expected to touch.
  It is set with `lym board upsert` and stored cleaned and deduplicated.
  The board refuses an absolute path, a path that climbs out of the repository, a backslash, a colon or an empty path.
  A project carries none.
- **Chaining rule** (`boardengine.ExpectedOverlap`). Two tasks overlap when a path of one is equal to or under a path of the other.
  When either task has no paths, the rule falls back to a shared module label.
- **A started run's own paths.** Once a run has started, the board uses the paths its branch changed against its parent,
  plus the directories its plan's cards target, in place of its `touches`.
  `boardcli` wires that reader through `fabricengine` and `planparser`.
  When the run's worktree is not on this machine, or nothing reads, the task falls back to its `touches`.
- **Sibling notice.** A pair that overlaps on paths names the shared paths and asks for a chain with `lym board set-deps`.
  A pair matched on labels alone names the task or tasks with no `touches`.
  For that pair the notice asks for `touches` to be set and the pair judged by paths, not for a chain.
  `Sibling` gains `paths` and `unpathed`, and its `labels` now appears only on a pair matched on labels.
- **`lym board deps audit`.** A new read-only verb.
  It lists each open task's `depends_on` links to an open task where the two tasks share no expected path, with both tasks' paths.
  It never removes a link.
  A task that builds on another task's result still needs its link, so the list holds candidates for a writer to judge.
- **Release offers and triage waits** use the same rule.
  The waits of `lym board release-offers` read started runs' paths.
  A triage line's note waits compare recorded `touches`.
  The triage agent may now set `touches` in its create and release writes.
- **Instructions.** The board skill, the triage spec and the draft-offer stencil now say to chain tasks only where their paths meet.
  A wait that rests on a module label alone means `touches` should be filled in, not that the tasks should be chained.

## Design decisions

- The path rule covers the release-offer waits and the triage waits as well as the notice.
  Those waits chained tasks on labels too, and the notice alone would have left that in place.
- Triage note waits compare recorded `touches` only, and never read a run's paths, because that read needs the board command's hub location.
- A plan target at the repository root is not counted as a path.
  Every other path lies under the root, so counting it would make every pair overlap.
- The audit skips a link if either end has no paths, or if it points at a project, a note, another hub's entry, or a done or abandoned task.
- Moving the notice wording out of `internal/boardcli/cli.go` shrinks that file, and its file-length ratchet entry drops to match.

## Not run here

- The real run-path reader has not been exercised against a live started run.
  The tests drive the rule through an injected reader, and drive the CLI over tasks that have no run.

## Merge danger

**Door:** one-way
**Blast radius:** board
