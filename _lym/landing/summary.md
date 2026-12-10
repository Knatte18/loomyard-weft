# lym's git runs its own hooks and no program the repository config names

## Why

Every git call lym makes runs outside every tent, and it used to honour the repository's own hooks and the program-running keys in its config (`docs/research/llm-code-run-unconfined.md`, path 9).
A hook, filter, merge driver, fsmonitor, textconv, ssh command, credential helper or signing program an agent wrote into a worktree's `.git/config`, an included file or `.gitattributes` would then run at lym's next commit, checkout, merge, diff, push or status.

## What changes

- **`internal/gitexec`** builds every git child's arguments in one place (`confine.go`).
  Every child except a `git config` call starts with:
  - `-c core.hooksPath=<per-user lym state dir>/git-hooks`, a directory outside every worktree (`lymdirs.GitHooksDirName`);
  - `-c core.fsmonitor=false`;
  - `--no-ext-diff --no-textconv` after `diff`, `log` and `show`, and `--no-textconv` after `blame`;
  - one `-c` override for each program-running key that the local or worktree config sets, or that a file either one includes sets.
    The keys covered are `core.sshCommand`, `gpg.program` and `gpg.<format>.program`, `filter.<x>.clean|smudge|process|required`, `merge.<x>.driver`, and every `credential[.<url>].helper`.
- An overridden key takes the operator's last value from the system, global or command scope.
  With no such value, it takes one that runs nothing the repository named:
  git's default ssh or signing program (`GIT_SSH` is honoured, and `GIT_SSH_COMMAND` already wins over config), an empty filter with `required=false`, or a merge driver of `git merge-file --marker-size=%L %A %O %B`, which merges as the text driver does.
  A repository credential helper empties the helper list with `credential.helper=`, then the operator's own helpers are added back in order.
  So `gh auth git-credential` and the other global helpers keep working for Bolt pushes.
- `repoconfig.go` reads the config with one `git config --list --show-scope --show-origin -z` per directory and environment.
  It keeps the answer until one of these files changes: a file the read came from, an include target, the common config, `config.worktree` or `HEAD`.
  Each file is stamped before the read that depends on it.
  A file first named by a read gets a stale stamp, so the next call reads again.
- **`internal/fabricengine`** installs its post-checkout drift-warning hook into that hooks directory and rewrites it only when its content differs.
  It no longer writes into the repository's hooks directory, and it no longer chains a hook it finds there as `post-checkout.user`.
  `gitrepo.Repo.HooksDir` has no caller left and is removed, together with its boundary pin and the `chainUserHook` destructive-guard entry.
- `PATTERN-gitrepo-client-boundary` gains a Repository programs rule.
  The study's preamble and index entry record that path 9's gitexec change is done, and that its read-only session policy and the other paths are still open.

## Design decisions

- `git config` calls stay unconfined.
  They run no hook or program, and a `-c` override would mask the repository value that lym reads through them.
- `.gitattributes` is still read: lym's own checkouts rely on its `eol=lf` pins, so `--attr-source` with an empty tree was not an option.
  Attributes only name a driver, and the driver's program comes from config, which is overridden.
- `include.path` cannot be skipped through `-c` or the environment.
  An included file is still read, but its keys report the including file's scope and get the same overrides.
- A key whose name contains `=` cannot be expressed through `-c`, so the call fails rather than running unconfined.
- Program-running keys outside this task's list are not overridden.
  Examples are `remote.<name>.uploadpack`, `url.<base>.insteadOf` to `ext::`, `core.alternateRefsCommand` and `core.askPass`.
  The package doc names them as a bound.
- The config read is kept per directory so that each git call does not double its spawns.
  A file rewritten in place within one tick of the file system clock and at the same size keeps the old answer.
  The package doc names this as a bound.
- lym's hook now runs on every checkout lym makes, in any repository.
  An operator's own `git checkout` outside lym no longer gets a freshly installed warning hook.

## Tests

- `TestRepositoryOverrides` and `TestWithNoDiffPrograms` (tier0) cover the override rules row by row: credential reset and restore, ssh fallbacks, signing aliases, filters, merge drivers and the `=` refusal.
- `TestRun_StartsNoProgramTheRepositoryNames` (tier1, Unix) sets up a repository whose `.git/hooks`, an included config file (`core.hooksPath`, `core.fsmonitor`, a filter, a merge driver, a textconv, `diff.external`) and `.gitattributes` each name a marker-writing program.
  The included file appears only after two calls have already read the config.
  The test then runs a commit, checkouts, a merge, a diff, `log -p`, `show` and a status through `gitexec.Run`.
  Only lym's own post-checkout hook leaves a marker, and the merge still produces the text merge of both sides.
- The fabric add flow now checks that the hook landed in lym's hooks directory with the embedded content and is executable.

## Merge danger

**Door:** two-way
**Blast radius:** git

Every git call lym makes now carries these arguments, so a mistake fails or changes every git-driven verb.
`docs/research/README.md` and the study's preamble are also edited by another in-flight change, and that text may conflict.
