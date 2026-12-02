# fabricengine: one snapshot reader keyed on the core's fields

The engine's verbs each kept their own read function over the snapshot fields their rule asks for, a `switch` over `fabriccore.Field` that reread whatever it was handed.
This change gives `internal/fabricengine` one snapshot reader that every verb in the first set reads through, and moves the repository-local upstream key reads in process.

## The reader

`snapshotReader` (`internal/fabricengine/snapshotread.go`) holds a registry of one read function per `fabriccore.Field`.
The hub-wide fields (worktrees, local and origin refs, anchors, records store, pending teardowns, seams) are registered by the reader itself;
a verb registers the reads of its own fields on it, and a verb's read of a hub-wide field replaces the shared one.

- **Once a phase.** Within one run of a rule, a field is read once a phase.
  It is read again in that phase only when an answer's `Reread` names it,
  and a field asked in a later phase is read again then, under the lock that phase took.
- **Cursor fields.** Some rules walk items by asking the same field again in one phase:
  the reconcile sweep asks its pair fields once per pair, a teardown asks origin's tips and tags once per store,
  the remote-warp sweep asks its candidate before and after the tag pushes, and the takeover landing asks its branch and retry once per retry.
  The reader registers those as cursor fields, read on every ask, so the rules stay as they are.
- **Publishing.** Several verbs' runners change the verb's own facts, and the old read copied them into the snapshot after every action list, an empty reread included.
  A verb sets that copy as the reader's publish step, which runs after every read and reread.
- **Handles.** The reader opens one `gitrepo.Repo` per directory and keeps it.
  Its reads use it, and origin reconcile's lock callback takes the remote-refs locks through it.
- **In-process refs.** `branchTip`, `branchExists` and `localRefs` read through go-git when the repository's ref storage is `files`
  and through git otherwise, probing the storage once per directory through `internal/dotgit`.
  The cleanup sweep and the task-branch discard now read the orphan's and the branch's tips this way instead of through `git for-each-ref`.

`runRule` now takes a `fieldReader`, which separates a phase's read from the reread after an action list.
The verbs moved onto the reader are add, clone, checkout, cleanup and its remote-warp sweep, prune, remove and the remote teardown, the settling of a gone pair, takeover and its landing, the task-branch discard, reconcile and origin reconcile with its ended-run teardowns; each loses its own read function.
Every other verb passes its read function as a `snapshotRead`, which reads on every ask exactly as before.

## Config reads

`gitrepo.Repo.LocalConfig` reads a `remote.<name>.<key>` or `branch.<name>.<key>` key from the repository's own config file through go-git's `Repository.Config`, with no git process.
It refuses any other key, since global and system config, which go-git's `ConfigScoped` would merge, are not read.
The engine's two reads of a records branch's `branch.*.remote` and `branch.*.merge` keys use it.

## Design decisions

- The rules in `internal/fabriccore` are unchanged.
  Where a rule loops by asking a field again through `Read` instead of naming it in `Reread`, the engine marks that field a cursor rather than changing the rule.
- The hooks path already has its typed read, `gitrepo.Repo.HooksDir`, which runs `git rev-parse --git-path hooks`, so no new one is added.
- The detach verbs run no rule; `ReadDetachState` opens its handle through a reader built for the call.
- Ancestry and ahead/behind reads, `git status` reads and the per-branch fetch of the remote teardown are as before.
- The exported API of `internal/fabricengine` is unchanged, and no package outside fabric changes.
- The takeover's teardown-lock acquire now signals the package's lock-wait test seam, as the merge and push locks already do,
  so a test can park it on a held lock.

## Tests

- `TestTeardownLock_TakeOverMovesOntoTheTipPushedWhileItWaited` holds a run's teardown lock while `TakeOverRun` waits on it, and pushes a commit to the pair's code branch on origin from another clone meanwhile.
  The takeover reads its directories before the lock and fetches under it, so it moves the pair's local code branch onto the commit pushed during the wait.
- `TestLocalConfig` covers `LocalConfig` over a remote's URL, a branch name with dots, a key's last part in another case, an empty value, unset keys and refused keys.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
