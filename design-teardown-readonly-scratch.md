# Worktree-Teardown fails on read-only directories in scratch

`teardown-readonly-scratch` · Note · bug, landing, fabric

## Seen

Run `tent-policy-prob-followup-5959d9` blocked at Worktree-Teardown on 2026-12-11.
The weft worktree was deregistered, but removing its directory failed with Permission denied.
Under `.lym/scratch/timing/worst` in that worktree, 1159 directories had mode `dr-xr-xr-x`:
`cache/`, `synced/`, `data/`, `marketplaces/` (including `.git/objects`) and `store/`.
This looks like a read-only module or plugin cache that a timing run wrote into scratch.
RemoveAll cannot delete the children of a directory without owner write, so a resume fails the same way.
The orch settled it by hand with `chmod -R u+w` on the leftover tree and a resume.

## Idea

Before its removal fails, the teardown makes every directory under the worktree owner-writable and then retries.
The directory belongs to the run, so nothing outside it is touched.
A test covers a worktree whose scratch holds a read-only directory tree.
