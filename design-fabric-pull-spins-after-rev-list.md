# fabric pull spins minutes in process after the Bolt rev-list, holding the board lock

`fabric-pull-spins-after-rev-list` · Note · bug, fabric, git, board

Imported from [issue #451](https://github.com/Knatte18/loomyard/issues/451).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `_bolt/.lym/locks/board.lock`.

## What happens

`lym fabric pull` in the loomyard prime runs for minutes at one full CPU core, while a plain `git fetch` of the same warp and weft takes about 2 s.
A run stopped by `timeout 90` had used 66 s user and 27 s sys and had not finished.

## Trace

`lym fabric pull -vv` spawns 22 `merge-base` calls in the warp, then `config`, `remote` and `fetch` twice in `_bolt`, then two `rev-list` calls in `_bolt`.
After the second `rev-list` no git process is spawned at all: lym computes in process.
While it does, it holds `_bolt/.lym/locks/board.lock` and `loomyard-weft/.git/worktrees/_bolt/lym-push.lock`, so other lym verbs in the hub stall behind it.
`/proc/<pid>/io` showed `rchar` 573 MB with `read_bytes` 45 MB, so it reads object data from the page cache over and over.

## Likely cause

The Bolt checkout holds 44353 commits on its first-parent chain.
The in-process phase matches a go-git walk over that history:
`gitrepo.Repo.Log` with a `PathPrefix`, which `readEndedStep` uses for `FieldEndedHistory`, decodes every commit and diffs trees in process.
`internal/gitrepo/firstparentreads.go` already says that such a walk takes tens of seconds where git's takes a fraction of one.
I have not confirmed which call the time goes to, since ptrace is not allowed on this machine.

## State when seen

- loomyard warp at `64fee3ed7`, 65 commits behind origin.
- `main-weft` 854 commits behind origin and 0 ahead.
- lym binary built from `64fee3ed7`.
