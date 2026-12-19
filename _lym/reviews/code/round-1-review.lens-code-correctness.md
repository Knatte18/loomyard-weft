```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness review of the diff. For each changed function and branch I ran one concrete case through the code.

**Cases run**

- `DropRemoteTracking`, tracking-ref branch:
  - Absent ref in a files-backend repo: skips `update-ref`. Correct.
  - Present ref: runs `update-ref -d`. Correct.
  - A ref read error other than not-found: falls back to git. Correct.
  - Reftable repo: `RefSHA` returns not-found, so the drop is skipped and the ref stays. **Wrong.**
- `DropRemoteTracking`, upstream keys:
  - New branch with no keys: skips both. Correct.
  - Mixed-case branch `Feat`: the listing keeps the subsection as written, so the key matches. Correct.
  - Dotted branch `a.b`: the key matches. Correct.
  - Key held only through an include of the local file: scope is local, so git runs, answers exit 5, and that is tolerated. Correct.
  - Key held only in the worktree scope: skipped; git would also answer exit 5. Same result.
  - Config read in process fails: `answered` is false, so git runs as before. Correct.
- `headLacksUpstreamInProcess` and `HasUnpushed`:
  - Detached HEAD: true. Git's `@{u}` fails and folds into true. Correct.
  - Branch with no `branch.<b>.merge`: true. Correct.
  - Merge set without a remote: falls back to git. Correct.
  - `HeadRef` error: false, so git runs. Correct.
  - Wrapped handle: the listing is unanswered, so git runs. Correct.
  - Reftable repo: HEAD reads as `ref: refs/heads/.invalid`, which gives branch `.invalid` with no merge key, so the answer is true with no git. **Wrong.**
- `rangeEndsMeetInProcess` and `FirstParentMessages`:
  - `X..X` with full refs: nil, the same empty list git gives. Correct.
  - `A...B`: `to` is `.B`, so false and git runs. Correct.
  - `..B` and `A..`: false. Correct.
  - Different ends: git runs. Correct.
  - An end that fails to resolve, reftable included: false. Correct.
  - Caller form `<sha>..refs/heads/<b>`: both ends resolve the way git resolves them. Correct.
- `repairMovedWorktreeInProcess`:
  - Moved worktree with an absolute registration: writes the real path of `<path>/.git` plus a newline. That matches what git 2.53's `worktree repair` wrote in a throwaway repo. Correct.
  - Main worktree, another repository's `.git`, missing or relative registration, `EvalSymlinks` failure: false, so git runs. Correct.
  - Write failure after truncate: false, so `git worktree repair` runs and rewrites the file. Correct.
  - `.git` file holding a relative gitdir: git also rewrites the `.git` file as absolute; the in-process path leaves it relative. **Differs from git** (low impact).
- `landingRunsDone` and `unsettledOf`:
  - Empty landings: early return. Correct.
  - Board dir absent: empty map, so every landing stays unsettled, as before. Correct.
  - Slugs all in the board file: no history read. Correct.
  - Mixed slugs: one `readEndedSet` over the unread ones. Correct.
  - Read error: nil map and the error, and `heldByRefOrLanding` returns the error. Correct.
  - Slug listed twice in the board file: the last entry's `Ended` wins, where the old code returned the first match. **Changed behaviour.**
  - Deleting from the map while ranging over it is safe in Go.
- `Clone` with `Config`: empty Config adds no args; `--config k=v` lands in the new repo's local config, so `disableStoreAutoGC` later skips the write. Correct.
- `post-checkout.sh` with `$PWD`:
  - `worktree add`, including through a symlinked parent: `$PWD` matched `--show-toplevel` (physical) in my run. Correct.
  - `git -C subdir`: git chdirs to the top level and the inherited PWD fails the shell's inode check, so the physical path is used (from how the shell picks `$PWD`; not run). Correct.
  - Caller whose inherited PWD is a logical path through a symlink: `$PWD` keeps the symlinked spelling while the old git call gave the physical path. **Differs.**

**Findings**

1. MEDIUM, design. `internal/gitrepo/push.go:37` and `:59-73` (diff 002 lines 37 and 59-73). The new in-process early answers in `DropRemoteTracking` and `headLacksUpstreamInProcess` skip the ref-backend check that `readsInProcess` makes (`internal/gitrepo/inprocess.go:65-76`).
   - Evidence: `internal/gitrepo/doc.go:41` says such reads run git for a repository whose refs are in a backend other than files.
   - On a reftable store, `RefSHA` answers not-found, so the stale tracking ref is never deleted.
   - `HeadRef` reads HEAD as branch `.invalid` (seen in a `git init --ref-format=reftable` repo), so `HasUnpushed` answers true with no git even when HEAD is at its upstream.
   - That brings needless pushes in `PushCoalesced`, `boardengine` sync and others, plus a wrong "unpushed" verdict.
   - Fix: gate both on `r.readsInProcess()`.
2. LOW, design. `internal/fabricengine/landing.go:76-78` (diff 001). With a slug listed more than once in the ledger file, the new loop keeps the last entry's `Ended`; the old `landingRunDone` returned the first match's. A ledger holding a slug twice decides done-ness differently than before, against "production behavior stays the same". Evidence: diff 001, old lines 73-76 against new 76-78.
3. LOW, design. `internal/gitrepo/worktreewrites.go:264-292`. The doc says it reports false "wherever git's repair could do more or write otherwise". But git's repair also rewrites the worktree's `.git` file to an absolute gitdir: in a throwaway repo, a relative `gitdir: ../../.git/worktrees/stage` came back absolute after `git worktree repair`. The in-process path accepts a relative `.git` file and leaves it relative. Fix: also require the `.git` file's gitdir line to be absolute, or narrow the doc's claim.
4. LOW, design. `internal/fabricengine/post-checkout.sh:121` (diff 001). When git's cwd was reached through a symlink and the inherited `PWD` names that logical path, `$PWD` keeps the symlinked spelling while `git rev-parse --show-toplevel` gave the physical one. In the run: `PWD=…/lnk/final` against `TOP=…/out/final`. When the worktree leaf itself is a symlink, `BASE` differs, so `WEFT_WORKTREE` names another sibling and the drift warning is skipped. Go's `os/exec` sets `PWD` to `Dir`, so lym's own checkouts with a symlinked `Dir` take this path. Fix: use `$(pwd -P)`, which costs no git.

Outside my lens, in a sentence each:
- `clone.go` now writes `gc.*`/`maintenance.*` keys, which `PATTERN-fabric-boundary` reserves to `housekeeping.go`.
- The comment at `post-checkout.sh` ("git answers an absolute path with no trailing slash") still credits git with the path that `$PWD` now supplies.

Throwaway repositories created and removed: `.scratch/gitcheck-code-correctness` and `.scratch/gitcheck-code-correctness-2`.

Tool calls:
1. `gogit.go` `goGit` and `git --version`: whether go-git reads gate on the ref backend; the manifest held only `readGoGit`.
2. `gitrepo/doc.go:36-56` and a reftable `init`: the backend rule's wording and what reftable's HEAD holds.
3. Throwaway repo run of `worktree repair` and the hook's `$PWD`: git's real write behaviour isn't in any file.
4. `rm -r` of the throwaway repos: cleanup.
