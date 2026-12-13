# Card 5 — tenting-host-git-policy

**Create:**
- `internal/tenting/hostgitpolicy/grants.yaml`
- `plan:internal/tenting#PlaceholderStageDir` -> `const PlaceholderStageDir = "stage_dir"`
- `plan:internal/tenting#RefusedExitStatus` -> `const RefusedExitStatus = refusedStatus`
- `plan:internal/tenting#HostGitConfigDir` -> `func HostGitConfigDir(hubPath string) (string, error)`
- `plan:internal/tenting#ForHostGit` -> `func ForHostGit(tenterPath, configDir, worktreeRoot, stageDir string) (Confinement, error)`
- `plan:internal/tenting#HostGitRefusal` -> `func HostGitRefusal(configDir string) error`
- `plan:internal/tenting#Confinement.Wrap` -> `func (c Confinement) Wrap(program string, args []string) (string, []string, []string)`
- `plan:internal/tenting_test#TestForHostGit` -> `func TestForHostGit(t *testing.T)`

**Uses:**
- `internal/tenting#ForAgent`
- `internal/tenting#Confinement`
- `internal/tenting#Confinement.Argv`
- `internal/tenting#Confinement.ApproveLine`
- `internal/tenting#readGrantsSections`
- `internal/tenting#PlaceholderGitDir`
- `plan:internal/lymdirs#TenterGitDirName`

**After:**
- `1-lymdirs-host-dirs`

**Intent:**
Ship D7's second policy and the constructor beside `tenting.ForAgent` that fills it.
The Go code goes in a new file `internal/tenting/hostgit.go`, since `tenting.go` stands at 986 lines and the file-length cap is 1000.

`internal/tenting/hostgitpolicy/grants.yaml` (new) is tenter's policy for every host git child that reads or writes a worktree or its index.
It opens with a comment block, as the agent policy's does: who copies it where (the operator, into `HostGitConfigDir`'s directory, approving it with the line `ApproveLine` renders), and what a child can still reach (D7's Bound: a stage can read a file of the common dir into a blob; a program a child runs inherits the write on objects; without the namespaces layer nothing under `read_only` is mounted).
- `placeholders`: `worktree`, `git_dir`, `git_common_dir` and `stage_dir`, each `{kind: dir}`.
- `grants`: `[read, write]` on `${worktree}`, `${git_dir}`, `${git_common_dir}/objects` and `${stage_dir}`; `[read]` on `${git_common_dir}`;
  the read and exec grants git needs to start, copied from the agent policy's: `/usr`, `/bin`, `/lib`, `/lib64` `[exec]`, `/etc` and `/proc` `[read]`, `~/.gitconfig` and `~/.config/git` `[read]`, `~/.local/state/lym` `[read]` (lym's hooks directory), `/dev/null` `[read, write]`.
  No grant writes `${git_common_dir}/refs` or `/logs`, which no confined child writes, since the broker refuses every operation in the prime, whose admin dir is the common dir (D6).
- `read_only`: `${git_dir}/commondir` (`missing: skip`), `${worktree}/.git` (`type: file`, `missing: refuse`) and `${git_dir}/config.worktree` (`missing: forbid`).
- `env`: `keep: [PATH, HOME, USER, LOGNAME, LANG, LC_*, TZ, XDG_CONFIG_HOME, GIT_INDEX_FILE, GIT_OPTIONAL_LOCKS]`, no `set`.
- `network`: `access: none`, `local_tcp: deny`; tenter refuses a grants file without its `env` and `network` sections.
The policy has no `git_check` section, so tenter's freeze never holds a start under it.

`PlaceholderStageDir` names the stage's private directory; `RefusedExitStatus` exports tenter's refusal status (125), so `fabricengine` tells a refused start of a wrapped git from git's own failure.
`HostGitConfigDir` answers `<UserStateDir>/<TenterGitDirName>/<Hash8(hubPath)>`, through `standalonestate`.
`ForHostGit` answers the Confinement a host git child runs in: `Tenter` tenterPath, `ConfigDir` configDir, and `Values` filling the four placeholders,
`git_dir` and `git_common_dir` read through `dotgit.Read(worktreeRoot)` as `forAgent` reads them.
It sets no Session mark, no TempDir and no Env, so no child carries `LYM_TENTED`.
An empty tenterPath is an error, a fail-loud wiring guard with no way-forward text and no test row:
`runBrokered` refuses a missing tenter before either host kind runs, and a Confinement with no tenter would start git unconfined.
It refuses a configDir that holds no `grants.yaml` with `HostGitRefusal(configDir)`.
`HostGitRefusal` is the refusal of an operation while the host-git policy is missing or not approved, with nothing changed:
its way forward copies the shipped policy, `internal/tenting/hostgitpolicy/grants.yaml` in the loomyard repository at the commit the running lym was built from, into configDir, and approves it with `Confinement{ConfigDir: configDir}.ApproveLine()` from a host shell.
`fabricengine` (card 7) answers it too when its check of the confinement is refused, as for a config directory not approved, and when a wrapped git outside the freeze verb exits `RefusedExitStatus`.
`Confinement.Wrap` is `Argv` in `gitexec.Wrap`'s shape: it answers `Argv(program, args, nil)` and `TENTER_CONFIG_DIR=<ConfigDir>` as the wrapper's variable, the zero Confinement answering program and args unchanged.
The package doc comment in `tenting.go` gains a sentence for the host-git policy beside the agent policy's.

`TestForHostGit`, tier0, in `tenting_test`, asserts in rows:
the four values over a linked worktree written by hand with no git process, `git_dir` its admin dir and `git_common_dir` the common dir:
the layout is the worktree's `.git` file holding its `gitdir:` line and the admin dir with its `commondir` file, both of which `dotgit.Read` reads as files, plus the admin dir's `HEAD`, since a `tier0` test starts no git;
a config directory with no grants file refuses with text naming `hostgitpolicy/grants.yaml` and the approve line;
`Wrap` answers tenter's run line with `--set stage_dir=...` and the config-directory variable;
and the shipped `grants.yaml` parses with `tenter.ParsePolicy`, passes `tenter.CheckEnv` and `tenter.CheckNetwork`, and declares exactly the four placeholders.
It adds about 0.3 seconds to a tier0 run.

**Commit:** 5: Ship the host-git policy and its confinement constructor in tenting
