# batten run reports origin unreachable when the task branch tip is a corrupt git object

`batten-corrupt-object-error` · Task · bug, batten, git · running · Code-Burler-Review

Imported from [issue #316](https://github.com/Knatte18/loomyard/issues/316).

Seen: after a hard crash, the task branch tip commit and four other loose objects in the prime's .git were empty files. lym batten run <slug> answered 'origin is unreachable, so the catch-up acted on no run' on every try, though every remote answered git ls-remote in about one second. lym beam status showed the real cause: runpusher's git rev-list failed with 'object file ... is empty'. Workaround: move the task branch to the last intact commit with git update-ref, delete the empty objects, git reset to rebuild the index, then lym batten run. Expected: batten reports the git error it hit (corrupt object, bad revision) instead of naming origin, and points at the corrupt ref.