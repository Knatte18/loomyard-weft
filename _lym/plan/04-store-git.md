# Card 4 — store-git

**Create:**
- `lymnet/internal/gitstore/store.go`
- `plan:lymnet/internal/gitstore#InitEmpty` -> `func InitEmpty(ctx context.Context, dir string, excludes []string) error`
- `plan:lymnet/internal/gitstore#TakePack` -> `func TakePack(ctx context.Context, dir string, pack []byte) error`
- `plan:lymnet/internal/gitstore#CheckOutTree` -> `func CheckOutTree(ctx context.Context, store, tree, dir, indexFile string) error`
- `plan:lymnet/internal/gitstore#VersionLine` -> `func VersionLine(ctx context.Context) (string, error)`

**Edit:**
- `lymnet/internal/gitstore#Run`
- `lymnet/internal/gitstore#environ`
- `lymnet/internal/gitstore_test#TestGitActsOnTheStoreAlone`
- `cmd/lym#bannedTokens`
- `pattern/PATTERN-test-speed.md`

**Uses:**
- `internal/gitexec#VersionLine`

**Intent:** Give the module's one git owner the four acts the farm server does with git, which it takes from `internal/gitrepo` and `internal/gitexec` today.

- `InitEmpty` runs `git init` in `dir` and writes `excludes`, one per line, into `.git/info/exclude`.
  It commits nothing.
- `TakePack` runs `git index-pack --stdin` in the store with `pack` on stdin.
- `CheckOutTree` runs `git read-tree <tree>` and then `git checkout-index --all --force` in `store`,
  with `GIT_WORK_TREE` set to `dir` and `GIT_INDEX_FILE` to `indexFile`, and removes `indexFile` before it returns.
- `VersionLine` returns the line `git --version` prints, trimmed.
- `Run` keeps its signature and its rules; its body moves into an unexported `run` that also takes further environment entries,
  which `environ` appends after the ones it sets.
  Only `CheckOutTree` passes any, so no inherited `GIT_` variable reaches a run as before.

`bannedTokens` and the list in `PATTERN-test-speed.md` gain `gitstore.InitEmpty`, `gitstore.TakePack`, `gitstore.CheckOutTree` and `gitstore.VersionLine`,
so no `tier0` file runs git through them.

`TestGitActsOnTheStoreAlone` (tier1) grows by one flow over a store of its own:
it makes a source repository with a tracked and an executable file, packs its tree with `pack-objects` through `Run`,
takes the pack into a store `InitEmpty` made, and checks the tree out.
It asserts the files' content and the executable bit, the exclude file's text, that the index file is gone,
and that a garbage pack is an error.

**ImpactSummary:** Additive inside one internal package; `Run`'s callers and behaviour are unchanged.
