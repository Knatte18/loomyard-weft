# Render the orch's launch prompt into ORCH.md beside HEDDLE.md

An orch session gets its instructions from three places: the heddle entries aimed at `orch-prompt`, the orch role, and the role's side files.
The heddle entries are appended to its system prompt, and its first message sends it to the role.
`HEDDLE.md` in the Bolt checkout shows the heddle entries, but no file showed the whole of what an orch reads.
Finding the role also meant digging through lym's source for `orch-role.md`.
This change adds `ORCH.md` at the Bolt checkout's root, beside `HEDDLE.md`.

## What ORCH.md holds

- A header that says the file is for reading only and how each part is changed:
  `lym heddle set` for a heddle entry, or an override for a shipped one, and a task on lym for the role and its side files.
- **System prompt**: every entry aimed at `orch-prompt`, in render order, each under a heading naming its slug and source.
  This includes the shipped `lym-glossary`.
  An entry with a condition is marked with its glob, as `HEDDLE.md` marks one.
- **Orch role**: the role's whole text, fenced, as it renders for a reader of the whole hub.
- **Side files**: a table of the `role-*.md` files the role lists.
  Each row gives the event that sends the orch to that file, taken from the role's own bullet for it.

The parts come in the order the session reads them: the system prompt at launch, then the role its first message points to.

## When it is rendered

`ORCH.md` is rendered at the same three points as `HEDDLE.md`:

- `lym heddle set` and `remove` render it under the Bolt write lock after each save, and the board's Bolt sync commits it with the store.
- Heddle's Bolt replayer claims it and renders it again after each replay, so another machine's copy never conflicts.
- The hub config reconcile that a new lym build runs renders it in its board write, so a new role reaches the file.
  A failed render is logged, the file is left as it was, and the walk carries on, as for `HEDDLE.md`.
  The walk snapshots `ORCH.md` with the overview and restores it on a failed reconcile.

## Design decisions

- **Rendering stays in `heddleengine`.**
  The file shows heddle entries, and only `heddleengine` renders those.
  The role is filled in `orchengine`, though, and `heddleengine` cannot import `orchengine`:
  `orchengine`'s in-package tests import `loomengine`, which reaches `heddleengine`, so the import would form a cycle.
  `heddleengine` therefore takes the role through an `OrchRoleReader` that `cmd/lym` installs, as it does the passage reader for shuttle.
  With no reader installed, `RenderOrchPrompt` writes nothing.
- **`orchengine.HubRole` renders the hub-wide role.**
  `RenderRoleFile`'s marker values are now built by `roleValues`, which `HubRole` shares.
  `HubRole` points the role to every request mail's side file.
  One orch's own copy points to one only while that mail can reach it, and the file's header says so.
  `HubRole` also returns the side files, read from the role's own bullets, so each event is written only in the role.
- **The system prompt section shows only the `orch-prompt` entries.**
  The header says the orch's system prompt also carries the entries `HEDDLE.md` shows for every session of its engine, plus lym's own launch text.
- **The operator layer is left out**, as in `HEDDLE.md`: the file is shared through the Bolt checkout, and that layer belongs to one machine.
- `RenderOverview`'s compare-and-write step moved into `writeChanged`, which both renders share.

## Tests

- `TestRenderOrchPrompt` (heddleengine, tier0) checks the file's sections and their order.
  It checks that the glossary comes before a repository entry and that an entry aimed elsewhere is left out.
  It also checks the widened fence around a role that holds a backtick run, an escaped pipe in a side file's event,
  that a second render changes nothing, and that nothing is written with no reader installed.
- `TestHubRole_ListsEverySideFileWithItsEvent` (orchengine, tier0) checks that the hub-wide role points to every request mail and keeps no comment or unfilled marker.
  It also checks that every on-demand file is listed once, in the role's order, with a one-line event.
- `TestReplayer`'s `NameAndClaims` now requires the replayer to claim `ORCH.md` at the root and not under a subdirectory.

## To check by hand

- `ORCH.md` shows only part of the orch's system prompt (`internal/heddleengine/orchprompt.go#orchPromptText`).
  Entries aimed at `claude-prompt` or `agents-prompt` also reach an orch session,
  but the file only points to `HEDDLE.md` for them instead of listing them.
  This was kept as built, since the file was asked to hold the role, the glossary and the `orch-prompt` entries.
  Confirm that the intro's pointer is enough for a reader who wants the full system prompt.

## Merge danger

**Door:** one-way
**Blast radius:** bolt

`ORCH.md` is committed to the Bolt checkout and pushed by the Bolt sync.
Reverting this change stops new renders but leaves the last pushed `ORCH.md` in the Bolt remote, where it goes stale.
A failed render fails a heddle write after its save, with a way forward, and is only logged during the reconcile walk.
It also fails heddle's Bolt replayer, which returns the render error:
the replay of that Bolt commit then does not land, so a broken role read would stall the Bolt sync, not only heddle.
