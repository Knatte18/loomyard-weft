# Name both tapestry.implementer values in its template comment

The template comment on `tapestry.implementer` in `internal/loomengine/tapestry.yaml` called `webster` "the only value".
The implementer table in `internal/shedrecipe/entries_implementer.go` also accepts `weaver`,
so `lym config tapestry --set implementer=weaver` already switches a hub to Weaver, and the comment hid that.

The comment now names both values:

- `webster`, the default, runs the Merriam session with one fork per batch;
- `weaver` runs each batch as a cold strand per attempt and climbs the `weaver.ladder` model ladder when an attempt fails.

It also says a task can choose its own implementer through its `run_settings`,
and that once either implementer has begun a batch the run keeps that implementer, whatever the key says.
The `docs/overview.md` line about the Webster row said the same "only value" and now names `weaver` too.

## Design decisions

- **A task can choose its implementer through `run_settings`.**
  `TapestryConfigSpec` puts `implementer` in `CategoryNone`, so the local layer may hold it,
  and the module is per-worktree, not hub-wide.
  `PrepareRunSettings` writes a task's `run_settings` into that local layer, and the Implementer row reads the key over the worktree's layer stack.
- **The run keeps the implementer of its begun batches.**
  `weaverengine.Active` makes the implementer that holds a begun batch the run's active one, and uses the setting only when neither has begun one.
  The comment states this so a reader does not expect a mid-run change of the key to switch implementers.

## Merge danger

**Door:** two-way
**Blast radius:** docs
