```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff through the code-correctness lens: every function and branch it adds or changes, each traced with one concrete input. One real defect turned up. Two findings sit on the test's edge.

**The list (function or branch, the case I ran, verdict)**
- `fixedOverrides` (`internal/gitexec/confine.go:24`): all three keys carry the values the record names; correct.
- `confinedArgs` with a `NewBare` handle's `["--git-dir=.", "config", "gc.auto", "0"]`: `subcommandAt` skips `--git-dir=.` because it starts with "-", so `config` is still found and left unconfined; correct. The same holds for `diff`/`show`, which still get `--no-ext-diff`/`--no-textconv`.
- `confinedArgs` with `["--git-dir=.", "fetch"]` (remote detection, `gitexec.go:276`): `subcommand` returns `fetch`; correct. The `=` form matters here: a two-argument `--git-dir .` would make `.` the subcommand, but `NewBare` never builds that form.
- `listConfig` in a bare working directory: it runs unconfined with no `--git-dir`, so with no global `safe.bareRepository` set, discovery still finds the bare repository; correct. The behaviour is unchanged from before.
- `Repo.run`/`runChecked`/`runCheckedStdin`/`runCheckedEnv`/`runCheckedWithin` with nil `gitDirArgs` (a `New` handle): `slices.Concat(nil, args)` gives the same args; correct. With `bareGitDirArgs`, `Concat` makes a new slice, so the shared slice is never aliased; correct.
- Paths in `gitrepo` that skip the run helpers: only go-git (`gogit.go:55`) and the `dotgit` geometry, and neither starts a git child; correct.
- `seedReadmeBare`/`initQuietBare`/`commitReadmeOnMain` on a fresh bare: `Init` runs from a `cwd` handle; `SetConfig`, `WriteBlob`, `WriteTree`, `WriteRootCommitAs` and `CreateBranchAt` all go through the run helpers with `--git-dir=.`; correct.
- `gitArgsFor` (`broadrig_test.go`): a checkout (`.git` dir or file) keeps its args; a bare (no `.git`, `HEAD` present) gets `--git-dir=.`; a missing directory keeps its args; correct.
- `verifiedSHA`/`bareBranchSHA` and the `pushround` `append(globalArgs, ...)`: the base is a fresh literal each call, so there is no aliasing; correct.
- `TestRun_EntersNoRepositoryTheCallDoesNotName`: the bare refusal and the `--git-dir=.` acceptance hold. With `diff.ignoreSubmodules=all` dropped, it fails (in scratch, a plain `status` showed ` M sub`). With `submodule.recurse=false` dropped, it still passes (in scratch, `-c submodule.recurse=false` alone still showed ` M sub`). Not fully correct: see findings 2 and 3.
- Side effects on unchanged `gitrepo` staged-change checks (`diff --cached --quiet` in `StageAndCommit`, `StageAllAndCommit`, `CommitEmpty`, `mergeWithoutCommit`, `reset.go`) when a submodule pointer bump is staged: wrong. See finding 1.

**Findings**

1. **MEDIUM, design.** The staged-change checks in `internal/gitrepo/merge.go:101` and `internal/gitrepo/gitrepo.go:175,231,303` stop seeing a staged submodule pointer change.
   - **Cause:** under the new `-c diff.ignoreSubmodules=all`, porcelain `git diff --cached --quiet` exits 0 when the only staged change is a submodule pointer change.
   - **Evidence:** in a scratch repo, `git add -A` staged `M  sub`, and `git -c diff.ignoreSubmodules=all diff --cached --quiet` returned rc=0 (it returns 1 without the key).
   - **Effects:**
     - `StageAndCommit` and `StageAllAndCommit` report nothing committed and leave the change staged.
     - `CommitEmpty` commits the pointer change inside a commit it calls empty.
     - A squash merge whose only change is a submodule pointer change is classified as `MergeAlreadyUpToDate`, since there is no `MERGE_HEAD` and HEAD did not move, and the squash is left unconcluded.
     - `reset.go:111` misses a staged pointer change in the same way.
   - **Fix:** pass `--ignore-submodules=none` on lym's own `diff --cached` checks. It only compares gitlink SHAs between the index and HEAD, so it never enters the submodule.

2. **LOW, design.** The test `TestRun_EntersNoRepositoryTheCallDoesNotName` (`internal/gitexec/confine_unix_test.go:186-231`) does not pin `submodule.recurse=false`. With that key dropped from `fixedOverrides` the test still passes, because `status` does not read `submodule.recurse`. The test claims to enforce that git stays out of submodules, but it covers only `diff.ignoreSubmodules`. Evidence: the scratch run above.

3. **NIT, design.** The refusal assertion at `confine_unix_test.go:205` accepts any `*GitError`. A failure for an unrelated reason in the bare directory would pass. It does not check that the stderr says "cannot use bare repository".

I created no throwaway repository. The scratch probes ran under `.scratch/bareprobe`, inherited from the handler's context, and I left it in place.

Tool calls:
1. `confine.go` lines 19–140, the `hostgate.go` and `gitexec` subcommand-detection grep: my context lacked `confinedArgs`'s subcommand detection.
2. `transport.go` `subcommand`/`subcommandAt` and `repoconfig.go` `listConfig`: needed to tell whether `--git-dir=.` shifts subcommand detection, and whether the unconfined config listing works in a bare directory.
3. The `seedlocalbares.go` `commitReadmeOnMain` body and a grep of `gitrepo` for git runs outside the run helpers: needed to confirm every bare-handle run gets `--git-dir`.
4. The `gitrepo.go` `StageAndCommit` header, `merge.go` classification, and callers of the commit and merge helpers: needed to judge how far the `diff --cached --quiet` regression reaches.
