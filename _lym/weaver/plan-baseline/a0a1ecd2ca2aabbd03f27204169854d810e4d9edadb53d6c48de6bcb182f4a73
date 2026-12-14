# Card 7 — gitshim-reading

**Create:**
- `internal/gitshim/doc.go`
- `plan:internal/gitshim#DecisionKind` -> `type DecisionKind string`
- `plan:internal/gitshim#Pass` -> `const Pass DecisionKind = "pass"`
- `plan:internal/gitshim#Forward` -> `const Forward DecisionKind = "forward"`
- `plan:internal/gitshim#Refuse` -> `const Refuse DecisionKind = "refuse"`
- `plan:internal/gitshim#Decision` -> `type Decision struct`
- `plan:internal/gitshim#Operation` -> `type Operation struct`
- `plan:internal/gitshim#Env` -> `type Env struct`
- `plan:internal/gitshim#Repo` -> `type Repo struct`
- `plan:internal/gitshim#RepoAt` -> `type RepoAt struct`
- `plan:internal/gitshim#Lookups` -> `type Lookups struct`
- `plan:internal/gitshim#Read` -> `func Read(argv []string, env Env, look Lookups) (Decision, error)`
- `plan:internal/gitshim#builtins` -> `var builtins map[string]bool`
- `plan:internal/gitshim_test#TestRead` -> `func TestRead(t *testing.T)`

**Uses:**
- `internal/strandbroker#GitRequest`

**After:**
- `5-strandbroker-git-rules`

**Intent:**
The shim's reading of D3 and D4 as a pure core: argv, the environment and three lookups in, a decision out, with no I/O of its own, so every corner is a tier0 row.
The package `internal/gitshim` (new) holds it in `read.go`; card 8 adds the shell that runs git, the hooks and the broker.
`doc.go` opens the package: the shim is lym's `git` inside a tented session, it reads each call and passes, forwards or refuses it, and the convenience bound of D1 (a session that calls the real git by path skips it, and D8's grants then refuse a write).

**Inputs.**
- `Env` holds the effective directory before `-C` (`Cwd`), the variables `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY` and `GIT_COMMON_DIR` as set (a set empty value counts as set), `CodeStore` (`LYM_CODE_STORE`), `Worktree` (`LYM_WORKTREE`) and `AdminDir`, the worktree's admin dir, which the shell reads with `dotgit.Read(Worktree)`.
- `Lookups` holds the functions the shell fills and the test fakes with literals; `RepoAt` holds the effective directory after `-C` and the call's `--git-dir`, `--work-tree`, `-c` and `--config-env` options:
  `Alias(at RepoAt, name) (expansion string, found bool, err error)`, the `alias.<name>` config read, which hands on all of those options, so it finds an alias of the repository the call names and one the call itself sets;
  `Repo(at RepoAt) (Repo, error)`, one read giving `Repo`'s `CommonDir`, `Toplevel` and `Prefix`, with `RealPath` applied to `CommonDir` and `Toplevel`, never to the relative `Prefix`, any of the three empty where git gives none, where the read hands on `--git-dir` and `--work-tree`, so a call that names another repository by those options is routed by the repository it names;
  `IsCommit(at RepoAt, rev) bool`, whether rev names a commit in the repository the call names, for `reset`'s commit-or-path choice;
  and `RealPath(path) string`, which the shell fills with `filepath.EvalSymlinks` falling back to the cleaned path.
- `builtins` is the set of git 2.53.0's builtin subcommand names (`git --list-cmds=builtins` at that version, written as a literal), so a builtin costs no config read.

**Reading (D3).** `Read` reads the global options git 2.53.0 takes ahead of the subcommand, then the subcommand:
- `-C <dir>`, repeatable, each joined onto the effective directory;
- `-c <k=v>`, and `--config-env`, `--git-dir`, `--work-tree`, `--namespace`, `--attr-source` (each with `=` or a separate value), `--shallow-file` (with a separate value only), `--bare` and `--exec-path=<path>`, each recorded and refused on a forwarded subcommand (below);
- the pathspec options `--literal-pathspecs`, `--glob-pathspecs`, `--noglob-pathspecs` and `--icase-pathspecs`;
- the neutral options, which it skips: `-p`, `--paginate`, `-P`, `--no-pager`, `--no-replace-objects`, `--no-lazy-fetch`, `--no-optional-locks`, `--no-advice` and `--no-literal-pathspecs`;
- the options that make git print and run no subcommand, `--html-path`, `--man-path`, `--info-path`, `--exec-path` with no value and `--list-cmds=<group>`, whose call passes, as `--version` and `--help` do;
- any other option, whose call passes whole, for git to take or reject.

No subcommand (`git --version`, `git` alone) passes.
A builtin outside D4's table passes with no lookup called.
A name that is not a builtin calls `Alias` once: a found expansion that opens `!` passes, since its shell command reaches the shim again; another expansion is split into words with git's quoting and read again in its place, up to git's alias depth; not found passes, as `git lfs` and other external commands do.
A subcommand in the table calls `Repo` once from the effective directory, with the call's `--git-dir` and `--work-tree`, except a hook's `add` (below).
Only the code store routes: with `CodeStore` unset every call passes with no lookup called,
and a call whose `CommonDir` is empty, or whose real path is not `CodeStore`'s, passes untouched (`.scratch/` repositories, test repositories under TMPDIR, bare ones included, the records worktree, Bolt, another checkout).
So `git --git-dir=<code store> commit -m x` from `/tmp` routes as the code store's and is refused for its `--git-dir`, never passed.

**The table (D4)**, in the code store:
- Forwarded, as `Operation`s whose fields mirror `strandbroker.GitRequest` (`Op`, `Pathspecs`, `All`, `Update`, `AllowEmpty`, `Mode`) plus what only the shell resolves: `Messages []string` (the `-m` values in order), `MessageFile` (`-F <file>`, `"-"` for stdin), `NoVerify`, and `Rev` (a reset's commit, `HEAD` when none):
  - `add` with pathspecs, `-A`/`--all`, `-u`/`--update`, `-q`/`--quiet` and `--`; `add` with neither pathspecs nor a mode passes, since git writes nothing for it;
  - `commit` with `-m`/`--message` (repeatable, `-m<msg>` and `--message=<msg>` too), `-F`/`--file` (`-F -` for stdin), `-a`/`--all`, `-q`, `--allow-empty`, `-n`/`--no-verify`, and the combined short forms such as `-am`, `-qm`, `-qam`, the cluster's `m` or `F` taking the rest of the cluster or the next word;
    `commit -a` answers two operations in order, a stage in update mode over the whole tree, then the commit (D4);
  - `reset` with `--soft`, `--mixed` or `--hard`, an optional commit and `-q`; with no mode it is `--mixed`, as git takes it, so `git reset HEAD~1` forwards a mixed reset and never passes to move the branch.
    A reset that names at least one path is the path form, which passes (D4: it writes only the admin dir's index).
    A path is a word after `--`, a positional after the first, or, with `--mixed` or no mode and no `--`, a sole positional that `IsCommit` does not name.
    Every other reset is the commit form, its commit the positional, or `HEAD` with none.
    So with `--soft` or `--hard` a sole positional is the commit with no lookup, since git takes no path with them,
    and a commit followed by a `--` with nothing after it is the commit form.
- Refused, with `Refusal` naming the form, the reason and the way forward that progresses from the call:
  - `commit --amend` (way forward: make a new commit, as lym's shell guard says); a commit with neither `-m` nor `-F`, or with both (way forward: give the message with `-m` or `-F` alone); a commit with pathspecs (way forward: `git add` the paths, then commit); `add -f` (way forward: lym never force-adds, keep the file out of `.gitignore` or leave it untracked); `add -p`, `-i`, `-e`, `-N` (way forward: stage whole files by path); any other flag on a forwarded subcommand, `reset --merge` and `--keep` among them (way forward: the forms D4 lists);
  - a pathspec opening `:` (git's magic), or a pathspec option among the global options (way forward: name the path plainly, relative to the current directory);
  - a forwarded subcommand given `-c`, `--config-env`, `--git-dir`, `--work-tree`, `--namespace`, `--attr-source`, `--shallow-file`, `--bare` or `--exec-path=<path>`, or run with any of the five location variables set, but for the hook's `add` below (way forward: run it again without the option, or with the variable unset);
  - a forwarded subcommand whose `Toplevel` is not `Worktree`'s real path, naming that checkout as outside the session's worktree;
    an empty `Toplevel`, as from inside the code store's own git directory, is refused by the same rule, naming the effective directory;
  - the write forms of `branch` (a delete, move, copy, force, upstream or description option, or a positional with no list option), `tag` (a delete, annotate, sign, force or message option, or a positional with no list option), `stash` (every form but `list` and `show`), `worktree` (every form but `list`), `notes` (every form but `list` and `show`), `reflog` (`expire`, `delete`), `symbolic-ref` (a delete or two positionals), and `checkout` and `switch` given `-b`, `-B`, `-c`, `-C` or `--orphan`;
  - `update-ref`, `merge`, `rebase`, `cherry-pick`, `revert`, `am`, `fetch`, `pull`, `push`, `gc`, `repack`, `prune`, `pack-refs`, `maintenance`, `replace`, `filter-branch`, `commit-tree`, `write-tree`, `mktree`, `mktag`, `hash-object -w`, and `apply` with `--index` or `--cached`.
  The ways forward: a commit in place of a stash, and, for a stash a commit hook runs, the commit again with `--no-verify`, which skips that hook; `lym fabric merge-in` for a merge in a merge task and lym's run for other merges, fetches and pulls and pushes; the host shell for the rest (D4).
  Every other subcommand passes.
- Pathspecs (D4): each is rewritten relative to the worktree root, `path.Join(Prefix, p)` cleaned, so the request carries no directory; one that climbs out of the root keeps its leading `..`, which `Decide` refuses as outside the worktree.

**A hook's `add` (D4).** An `add` with `GIT_DIR` equal to `AdminDir` and `GIT_INDEX_FILE` equal to `AdminDir/index`, both by real path, and the other three unset, is the commit hooks' own `add`:
git takes the current directory as the toplevel there, so `Read` calls no `Repo`, takes the root from `Worktree`, refuses a `Cwd` (after `-C`) outside it by real path, and rewrites each pathspec relative to the root from the current directory.
With `CodeStore` set, `AdminDir` lies in the code store by construction, so such an `add` is the code store's.

`Read` answers an error only when a lookup fails; the shell prints it and runs nothing.

`TestRead`, tier0, in `gitshim_test`, feeds argv, `Env` and literal lookups, and asserts the decision and its operations exactly; rows:
each forwarded form of D4 with its operations (`add` paths, `-A`, `-u`; `commit -m`, repeated `-m`, `-F file`, `-F -`, `-am`, `-qm`, `-qam`, `--allow-empty`, `--no-verify`; `reset --soft HEAD~1`, `--mixed`, `--hard` with no commit, and `reset HEAD~1` with no mode forwarded as mixed);
`--git-dir=<code store> commit -m x` from a directory outside every repository refused, naming `--git-dir`;
`--git-dir=<code store> reset --soft HEAD~1` and `--git-dir=<code store> reset HEAD~1` from there refused the same way,
with `IsCommit` faked to answer true only for a `RepoAt` holding that `--git-dir`;
`reset --hard HEAD~1 --` and `reset HEAD~1 --` forwarded as a hard and a mixed reset;
`commit -a` as a stage then a commit;
a pathspec given from a subdirectory rewritten relative to the root;
`-C` routing into the code store and out of it;
an effective directory through a symlink into another checkout of the store refused, naming it;
an alias expanding to `commit -m`, forwarded, and a `!` alias passing;
`--git-dir=<code store> ci -m x` from outside every repository and `-c alias.ci=commit ci -m x` refused, naming the option, with `Alias` faked to find `ci` only for a `RepoAt` holding that option;
a repository other than the code store passing, with `Repo` called and nothing forwarded;
an `update-ref` where `Repo` answers no `CommonDir` passing;
a call with `CodeStore` unset passing with no lookup called;
a builtin outside the table passing with no lookup called;
the path form of `reset` passing;
a refused write form of each refused family (`branch -D`, `tag -d`, `stash`, `update-ref`, `merge`, `push`, `hash-object -w`, `apply --index`), each naming its way forward;
`--amend`, a commit with pathspecs, a commit with no message, `add -f`, a `:` pathspec;
`-c`, `--git-dir` and a location variable on a forwarded subcommand refused;
`--no-optional-locks commit -m x` forwarded, and `--config-env=k=V commit -m x` refused, naming `--config-env`;
and an `add` with `GIT_DIR` and `GIT_INDEX_FILE` naming the caller's own admin dir and index forwarded from a subdirectory with its pathspec rewritten relative to `Worktree`, while the same `add` from outside the worktree refuses.
It starts no process and adds about 0.2 seconds to a tier0 run.

**Commit:** 7: Read a tented git call into pass, forward or refuse
