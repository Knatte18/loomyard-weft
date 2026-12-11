# Worktree-Teardown fails on read-only directories in scratch

`teardown-readonly-scratch` · Task · bug, landing, fabric · starting · Worktree-Create

## Seen

Run `tent-policy-prob-followup-5959d9` blocked at Worktree-Teardown on 2026-12-11.
The weft worktree was deregistered, but removing its directory failed with Permission denied.
Under `.lym/scratch/timing/worst` in that worktree, 1159 directories had mode `dr-xr-xr-x`:
`cache/`, `synced/`, `data/`, `marketplaces/` (including `.git/objects`) and `store/`.
This looks like a read-only module or plugin cache that a timing run wrote into scratch.
RemoveAll cannot delete the children of a directory without owner write, so a resume fails the same way.
After `chmod -R u+w` on the leftover tree, the resume failed again at the session-shutdown step.
That step runs `git status` in the weft directory, which git no longer knew: "fatal: not a git repository".
The run finished only after the directory had been deleted by hand.

## Idea

Before its removal fails, the teardown makes every directory under the worktree owner-writable and then retries.
The directory belongs to the run, so nothing outside it is touched.
A resume treats a weft directory that git has deregistered as a directory to remove, not as a worktree to check.
A test covers a worktree whose scratch holds a read-only directory tree.
