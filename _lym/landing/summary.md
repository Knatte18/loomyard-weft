# Prune autonomy forward files and answerer directories

The autonomy module wrote one file per forwarded item under `.lym/autonomy/forwards/` and one directory per answerer under `.lym/autonomy/answerers/`, and never removed either.
Both directories grew with every item the module took.
`Tick` in `internal/autonomyengine` now prunes them on each pass, so a module that crashed between a write and its settle leaves nothing behind for long.

## What changes

- A question's forward file is removed together with its relay entry, which `removeForward` drops once the question is answered, settled or handed on.
  The relay entry gains an optional `path` field naming that file; an entry without it names none.
- Any other forward file, such as a run post or a notice the module cannot see settle, is removed a week after its last write (`forwardRetention`).
  A file a relay entry still names is kept past the week.
- An answerer's directory is removed once no relay answerer entry names it.
  That also clears a directory left by an answerer start that failed between creating the directory and recording its entry.
- The new `prune.go` holds the sweep, and `Tick` runs it as the last step before the tick record is written.
  Like the other steps, its failure is logged once per episode and returned joined with the others.
- The role contract in `contracts/orchrole/orch-role.md` tells the orch that a forward file that no longer exists needs no action.
  `docs/overview.md` and the package doc state the retention rules.
  `docs/research/bug-hunt-sessions.md` and its index no longer leave the unpruned forwards as an open fault.

## Design decisions

- The bound is a fixed week and is not configurable.
- The sweep runs in the module's own tick, not in `lym cleanup`.
  Every dobby that runs the module therefore sweeps its own cache, and no second entry point needs the same logic.
- A forward file that fails to go at settle time is only logged; the retention bound removes it later.
  A removal failure never fails the relay step.
- A missing or non-directory forwards or answerers directory is treated as empty, since the write that needs it reports its own failure.

## Closes

No linked issue.

## To check by hand

- No run against a live dobby was made; the behavior is covered by the module's tests, which assert removal of a relayed question's file, of a stray and of settled answerer directories, and of a run post's file past the bound with an open question's file kept.
- An existing relay record written before this change has no `path` on its forward entries.
  No entry names their files, so the sweep removes them a week after their last write, even while the question is open.
  Confirm that is acceptable for forwards open at upgrade.

## Merge danger

**Door:** one-way
**Blast radius:** autonomy

The door is one-way because the change deletes data: a revert does not restore a forward file or answerer directory already removed.
A forward file the orch has not yet read, if it goes past the week, is not rewritten, so the orch finds it gone.
The `path` field is `omitempty` and an older binary ignores it, so the record format itself is not what closes the door.
