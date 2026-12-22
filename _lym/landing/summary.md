# Cut the ly:board skill to commands, and move its rules to the specs

The `ly:board` skill mixed the use of `lym board` with rules on who may take a step, and with rare error detail.
It is loaded in full by every session that keeps the board, and `internal/heddleengine/placement-rules.md` lets no skill body hold a job's rules.
The skill now holds the kinds, handles and labels in short, one example per common verb,
and pointers to `lym board <verb> --help`, `lym board policy`, `lym board entry-types` and `lym board intake rules`.
Only texts and `--help` change; no verb behaves differently.

## Where each rule went

Moved to a spec:

- Module labels on every entry, and the pick for one that spans the whole tool: `board-policy-notes-spec.md`.
- A wait goes in `depends_on`, never in the brief or body: `board-policy-notes-spec.md`, in place of its rule for notes alone.
- A body is laid out with headings and lists, since a single newline is a soft break: `board-policy-notes-spec.md`.
- `touches` on a task made or released, when two tasks overlap, and chaining tasks that overlap:
  the new `Paths and waits` section of `board-entry-types-spec.md`.
- What a `motif` task does, and what a Sketch's raddle task does: `board-entry-types-spec.md`.

Moved to `--help`:

- `list`: `parked` and `parked_by`.
- `labels`: the built-in type `sketch`, and how to add a label.
- `merge`: the removed entries' issues go to the upserted entry.
- `set-deps`: how long a wait on a note lasts.
- `queue`: where a fast-lane project's tasks start.
- `rename`: the entries under `mentions` are fixed by hand.
- `prune`: a task's landing sets the done status.
- `intake import`: inside a tent the comment and close are left to a host shell.

Deleted, since another text already states it:

- Who makes a task of a note, and merging suitable notes into one task:
  `board-policy-operator-word-spec.md`, `board-policy-tasks-spec.md` and the bundling rule of `board-entry-types-spec.md`.
- A body holds the design while it is unbuilt: `board-policy-notes-spec.md`.
- A run never rewrites its own entry's body or scope: `loom-fragment-run-limits.md`, and the board refuses it.
- Who sets or lifts a park: the orch role, and the board's refusal.
- Who moves the queue: `lym board queue --help`, the orch role and the refusal.
- A run's session makes and promotes no task and files a note instead: the refusal and `loom-fragment-run-limits.md`.
- `motif_reason`, and the recipe and profile of a task: `board-entry-types-spec.md`, `upsert --help` and `profiles --help`.
- A raddle task takes no `depends_on`, and a Sketch takes no other recipe: `promote --help` and the refusals.
- Dropping a link whose two tasks share no path: `deps audit --help`.
- Acting on the `notice` about shared paths or module labels: the notice says what to do.
- Turning a task's landing notice off or on: `upsert --help` names `beam.land_notice`, and the orch role shows the setting.
- A label upsert replaces the whole list: `upsert --help`, and the intake prompt says to keep every label.
- The intake verbs' payloads, vetting and closing as already fixed: each verb's `--help`, `board-intake-spec.md` and the intake prompt.

Deleted, since the command's own message says it:

- The warnings on a stored decision record older than the body, on steps a run is refused, and on refused `lym gate test` calls.
- The refusals of `--record-file`, `get --record`, a beam flag, an owner change, an unknown label, a task's priority and an edit of a claimed entry.

Deleted, since `--help` already says it: the repair of a half-done rename, the listing's columns, sort and project filter,
a project's `order`, `lane` and members, the release queue's order, and `merge --body-file`.

Deleted with no replacement, since no session acts on it: when a warning stays silent,
how the README renders waits, and that the status names the implementer at its row.
The skill also said triage breaks a Sketch down; that was wrong, as its raddle task does.

## Design decisions

- Two roles load `ly:board` without `board-policy`.
  The intake agent's prompt already states its label rule and its limits, and names `lym board policy notes` and `lym board intake rules`.
  The default `agent` role has no prompt of its own, so the skill itself tells its reader to print a step's rules before the step.
- The path rules stand in `board-entry-types-spec.md` because the triage agent, the orch and board sessions all read it.
  `beam-triage-spec.md` and the draft-offer instruction defined overlap themselves and now rely on that text.

## To check by hand

- The tests were not run before this description was written; `internal/boardcli` and `contracts/stencils` compile and vet clean.

## Merge danger

**Door:** two-way
**Blast radius:** board
