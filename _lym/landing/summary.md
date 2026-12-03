# Fabric verbs run through the runner registry, git only through gitrepo

The fabric engine runs each verb's rule through one runner per action kind,
and it now runs git only through typed `internal/gitrepo` methods,
with handles it opens once per run through the snapshot reader.
What a verb leaves on disk and on origin, and its refusals, are meant to stay as they were.

## Every verb runs through the runner registry

- The verbs still on their own runner maps move onto the registry in `internal/fabricengine/runners.go`:
  - pull, fast-forward, Bolt pull, hub pull and code-tip settle;
  - commit, hand-over and records replay;
  - merge and its lifecycle verbs, and the anchor change;
  - the side push and the pair push's records landing.
- A runner's facts come back on its outcome, and the rules read them there instead of from verb state a later read copied:
  - a merge start's attempt and a conclude's commit;
  - a content move's or an integration's commit;
  - a commit's SHA, an archive's tag and replay's picks and applies.
- Kinds that ran the same git effect merged:
  - the merge's sync fast-forward is now `ActionUpstreamFastForward`, and `ActionFastForward` is gone;
  - replay's set-aside tag is now a local `ActionTag`, and `ActionSetAsideTag` is gone.
  `ActionMergeReset` stays a kind of its own: it is a forced gate over both sides with no advance record.
- `runRule` takes the run's `*runEnv`. The runner-map type, `keepingLastError` and the per-verb runner maps are gone.
  The registry is filled at init, since some of its runners run a rule of their own through it.
- Some runners act on a handle the env carries:
  - a pull, a commit or a merge on its pair;
  - an anchor change on the change it holds;
  - a side's push on that push, whose rejection retry and wait log need it.
- The destructive runners, the merge reset and the restore of an anchor move's paths included, live in `destroy.go`.

## The engine runs git only through gitrepo

- Only `destroy.go`, for its destructive calls, and `housekeeping.go`, for `gc` and config writes, call `gitexec` to run git.
  The rest of the engine still uses `gitexec`'s error predicates to classify errors.
- The other git runs became typed `gitrepo` methods:
  - clone, init, config, remote, branch and tag writes;
  - blob, tree and commit-object writes, and an index build on a temporary index;
  - patch reads, `worktree add` and `worktree repair`, a tag push, and a fetch that runs under an already-held remote-refs lock.
  Each is listed in `gitrepoPinnedRunBoundMethods`.
- `destroy.go` no longer parses `git status` text. Its dirtiness checks read typed status entries.
- These calls moved into `destroy.go` because they can overwrite the index or working tree, or delete a ref:
  - the fork's index steps;
  - a held-records ref delete;
  - a clean checkout, a branch switch, a new branch checked out from origin;
  - an index unstage and `worktree prune`.
- `gitrepo` gains no destructive or `gc` method.

## Handles come from the reader

- `gitrepo.New` is called in one place in the engine: `(*snapshotReader).repo`, which opens one handle per directory.
- Runners use the run's reader, a `Fabric` takes its two handles from a reader, and helpers take a handle or a reader from their caller.
- An exported entry that no rule run reaches builds one reader for the call.
- A goroutine that reads beside a run builds its own reader, since a reader is not safe for concurrent use.
- No exported signature changed except `DropLocal`, which now takes a reader. Its only caller is in the engine.

## Review notes

- Git's commands may differ where a typed method replaced an inline call. Some inner error texts now carry a `gitrepo:` prefix.
- Several archive-path error messages collapsed into one line.
- A handle now lives for a whole run. If a directory were removed and re-cloned within one run, a later read could see the cached state of the old repository.
  The clone flow reads a standing hub's records store only on a path that ends in a refusal.
- Some exported reads that rule runs reach still build their own reader, such as `PathTracked` and `List`.
  They are correct, but they do not share the run's handles.
- `ProtectedBranchRefusal` still matches GitHub's refusal text inside a push error.
  It is exported, and its callers are outside the engine's git boundary.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
