# Read the heddle store without the Bolt lock when it is whole

A session could launch without its heddle file entries when another process held the Bolt checkout lock for 30s:
the read of `heddle.json` gave up, and only a WARN line recorded the gap.

`Renderer.read`, which renders, passages and file entries all go through, now works like this:

- It first reads without the lock and keeps the result when every store file it loaded is present, not blank and decodes.
  A held lock then does not delay it.
- Otherwise a git operation may have a file in mid-move, so it waits for the lock and reads again, as before.
- When the wait runs out, it reads once more without the lock and keeps that result unless the read fails.
  A hub with no `heddle.json`, or with `heddle.lym_override` on and no override file, so proceeds after the wait
  instead of failing.
- A failure now names the read's cause as well as the held lock.

Closes #526

## Design decisions

- No new lock is added. A store save replaces each file whole by rename, so a lock-free read never sees a half-written save.
- After a full lock wait, an absent or blank file is taken for a lasting state.
  One read cannot tell it from a file a git operation has in mid-move at that instant.

## To check by hand

- A lock-free read can be kept while it is stale or partial, in `Renderer.read` in `internal/heddleengine/render.go`.
  During a Bolt pull it can see origin's `heddle.json` before the local commits are re-applied.
  A `heddle.yaml` caught mid-rewrite drops the override layer.
  The function's doc comment states both.
- What holds the Bolt checkout lock for so long is not found, and the refusal in `Renderer.read`
  (`internal/heddleengine/render.go`) does not name the holder.
  The lock-free read keeps a long-held lock from failing a launch over a whole store.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
