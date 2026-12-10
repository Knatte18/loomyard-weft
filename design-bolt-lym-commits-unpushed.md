# Bolt commits from hub events and config reconcile are never pushed

`bolt-lym-commits-unpushed` · Note · bug, board, reconcile, stencil, dobby

Imported from [issue #431](https://github.com/Knatte18/loomyard/issues/431).

## What happens

On the quarry hub (shortname `qry`), commits lym makes itself in the Bolt checkout (`_bolt`) are never pushed.
After 30 minutes dobby posts `quarry: not yet on origin: the board, owed since <time> (30m), no pusher has tried it yet`, and the commits stay local until the orch runs `lym board sync`.
On 2026-12-10 this happened five times between 08:49 and 17:03 CET. The board was idle and no run was in flight.

Commits left unpushed each time were only these two kinds:

- `hub events: append`
- `lym: reconcile hub-wide config for build (<build> production /home/knatte/go/bin/lym)`, and once `lym: seed stencils (...)`

Example from one round, `git -C _bolt log origin/main..main`:

```
af32ca9 2026-12-10 17:03:42 +0100 hub events: append
4d3979e 2026-12-10 16:53:06 +0100 lym: reconcile hub-wide config for build (1fd1e575373c production /home/knatte/go/bin/lym)
0e00bca 2026-12-10 16:41:55 +0100 lym: reconcile hub-wide config for build (068ad5d35187 production /home/knatte/go/bin/lym)
379a092 2026-12-10 16:32:49 +0100 hub events: append
```

The board verbs push their own commits. The hub-event append, the config reconcile after a new build, and the stencil seed commit without a push and register no pusher, so the push-owed watcher's own text ("lym retries only a branch whose pusher retries it") leaves nobody to retry them.

Also seen: a `lym board sync` at about 09:50 left origin at `da04a94`, one commit behind the local tip `2a28a9a`, though the local status read even with `origin/main` until a fetch.

## Expected

Those commits are pushed with the same async push the board verbs use, or the push-owed watcher retries a branch that has no pusher, so the orch is not woken every 30 minutes to run `lym board sync` by hand.
