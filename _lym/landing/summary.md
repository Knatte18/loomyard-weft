# lym's git runs its own hooks and no program the repository config names

## Why

Every git call lym makes runs outside every tent.
It used to honour the repository's own hooks and the program-running keys in its config (`docs/research/llm-code-run-unconfined.md`, path 9).
A hook, filter, merge driver, fsmonitor, textconv, ssh command, credential helper or signing program an agent wrote into a worktree's `.git/config`, an included file or `.gitattributes` would then run at lym's next commit, checkout, merge, diff, push or status.

## What changes

- **`internal/gitexec`** builds every git child's arguments in one place, `confinedArgs` in `confine.go`.
  Every child starts with:
  - `-c core.hooksPath=<per-user lym state dir>/git-hooks`, a directory outside every worktree (`lymdirs.GitHooksDirName`, resolved by `gitexec.HooksDir`);
  - `-c core.fsmonitor=false`;
  - `--no-ext-diff --no-textconv` after `diff`, `log` and `show`, and `--no-textconv` after `blame`;
  - one `-c` override for each program-running key that the local or worktree config sets, or that a file either one includes sets.
    The keys covered are `core.sshCommand`, `gpg.program` and `gpg.<format>.program`, `filter.<x>.clean|smudge|process`, `merge.<x>.driver`, and every `credential[.<url>].helper`.

  The exceptions start unconfined: a `git config` call, the config listing the overrides are built from, the `--version` floor probe and `remote get-url`.
  None of them runs a hook or a program the config names.
- An overridden key takes the operator's last value from the system, global or command scope.
  With no such value, it takes one that runs nothing the repository named:
  git's default ssh or signing program (`GIT_SSH` is honoured, and `GIT_SSH_COMMAND` already wins over config), an empty filter command, or a merge driver of `git merge-file --marker-size=%L %A %O %B`, which merges as the text driver does.
  A trusted entry written with no value is passed on with none, so git still reads it as true.
  A repository credential helper empties the helper list with `credential.helper=`, then the operator's own helpers are added back in order.
  So `gh auth git-credential` and the other global helpers keep working for Bolt pushes.
- `repoconfig.go` reads the config with one `git config --list --show-scope --show-origin -z` per directory and environment.
  It keeps the answer until one of these files changes: a file the read came from, an include target, the common config, `config.worktree` or `HEAD`.
  Each file is stamped before the read that depends on it.
  A file first named by a read gets a stale stamp, so the next call reads again.
  A relative origin is resolved against the worktree's top directory, as git prints it.
- **`internal/fabricengine`** installs its post-checkout drift-warning hook into that hooks directory.
  It rewrites the hook only when its content differs or it is not executable, through a same-directory temp file and rename, so a checkout running meanwhile sees the old script or the new one whole.
  It no longer writes into the repository's hooks directory, and it no longer chains a hook it finds there as `post-checkout.user`.
  `gitrepo.Repo.HooksDir` has no caller left and is removed, together with its boundary pin and the `chainUserHook` destructive-guard entry.
- `PATTERN-gitrepo-client-boundary` gains a Repository programs rule.
  The study's preamble and index entry record that path 9's gitexec change is done, and that its read-only session policy and the other paths are still open.
- The fabric sandbox scenario for the drift-warning hook is rewritten for lym's own hooks directory:
  a repository's own hooks must stay in place and never run under lym's git.

## Design decisions

- `git config` calls stay unconfined.
  They run no hook or program, and a `-c` override would mask the repository value that lym reads through them.
- `.gitattributes` is still read.
  Attributes only name a filter or merge driver; the driver's program comes from config, which is overridden.
- `include.path` cannot be skipped through `-c` or the environment.
  An included file is still read, but its keys report the including file's scope and get the same overrides.
- A key whose name contains `=` cannot be expressed through `-c`, so the call fails rather than running unconfined.
- Program-running keys outside this list are not overridden.
  The package doc names a remote's upload-pack program and a URL rewrite to the `ext` transport as such bounds.
- The config read is kept per directory so that each git call does not double its spawns.
  A file rewritten in place within one tick of the file system clock and at the same size keeps the old answer,
  and a global config file created after a read is missed until a file the read depends on changes.
  The package doc names both as bounds.
- lym's git runs no hook but lym's own post-checkout.
  The repository's hooks, a global `core.hooksPath` and the pre-push and post-checkout hooks tools such as git-lfs install
  no longer run on lym's commits, checkouts and pushes, so a lym push uploads no LFS objects.
  An operator's own `git checkout` outside lym no longer gets a freshly installed warning hook.
- Inside a closed area the post-checkout hook is neither installed nor run.
  An area grants no access to lym's hooks directory, and no grant is added for it, since that would widen what an area can reach.
  The install logs a non-fatal warning there, and the add or clone goes on.
- A repository filter's `required` is not overridden, so a required filter left with no command fails the git call
  instead of storing or checking out unfiltered content.
  In a repository whose local config defines such a filter, as git-crypt or `git lfs install --local` writes,
  and whose operator's system or global config does not define the same filter keys,
  every lym checkout, add or merge of a path it covers fails.
  When the operator's own config defines them, as a global `git lfs install` does, the operator's values are passed on and the call works.
  A repository filter `process` over the operator's own clean or smudge fails the call too,
  since an emptied process turns theirs off.
- `TestCherryPick`'s failing commit step used a failing repository hook, which no longer runs.
  It now holds a lock on the branch ref instead.

## Tests

- `TestRepositoryOverrides` covers the override rules row by row: credential reset and restore, ssh fallbacks, signing aliases, filters, merge drivers, valueless entries, empty-named drivers and the `=` refusal.
- `TestWithNoDiffPrograms` checks where `--no-ext-diff` and `--no-textconv` go for `diff`, `log` and `blame`, and that other subcommands are left alone.
- `TestRun_StartsNoProgramTheRepositoryNames` (Unix) sets up a repository whose `.git/hooks`, an included config file (`core.hooksPath`, `core.fsmonitor`, a filter, a merge driver, a textconv, `diff.external`) and `.gitattributes` each name a marker-writing program.
  The included file appears only after two calls have already read the config.
  The test then runs a commit, checkouts, a merge, a diff, `log -p`, `show` and a status through `gitexec.Run`.
  Only lym's own post-checkout hook leaves a marker, and the merge still produces the text merge of both sides.
- The fabric add flow now checks that the hook landed in lym's hooks directory with the embedded content and is executable.

## To check by hand

- Inside a closed area, lym's post-checkout drift warning no longer fires, because the area cannot reach lym's hooks directory.
  Confirm this loss is acceptable for area users, and that `lym fabric add` or `clone` inside an area only logs the install warning.
- The rewritten drift-warning hook scenario in `tools/sandbox/SANDBOX-FABRIC-SUITE.md` was not run.
  Run it: after `clone` or `add` the hook sits executable in `<per-user lym state dir>/git-hooks/post-checkout`,
  a `lym fabric checkout` onto a diverged branch warns, and a repository hook in `.git/hooks` or under a repository `core.hooksPath` never writes its marker.
- In a repository using git-lfs or git-crypt with a `required` filter in its local config that the operator's system or global config does not also define,
  confirm lym's checkouts and adds fail loudly rather than store unfiltered content.
  With the filter defined globally too, confirm they work.
- Confirm a Bolt push with the operator's global credential helper still authenticates.
- The records store's refspecs are `remote.<name>.fetch` and `push` keys, which this change does not override.
  No test in the diff drives the records store or the farm tree stream under the new arguments.
  Run a records push and fetch, and a farm run that streams a tree, and confirm both still work.

## Merge danger

**Door:** two-way
**Blast radius:** git

Every git call lym makes now carries these arguments, so a mistake fails or changes every git-driven verb.
