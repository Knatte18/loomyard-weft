# Card 12 — area-cli-start

**Create:**
- `internal/areacli/doc.go`
- `plan:internal/areacli#Command` -> `func Command() *cobra.Command`
- `plan:internal/areacli#FindAreaHub` -> `func FindAreaHub(canonicalCwd string) (hubPath string, found bool, err error)`
- `plan:internal/areacli#hostGeometry` -> `func hostGeometry(hubPath string, file areaengine.File) (areaengine.Geometry, error)`
- `plan:internal/areacli#initCmd` -> `func initCmd() *cobra.Command`
- `plan:internal/areacli#showCmd` -> `func showCmd() *cobra.Command`
- `plan:internal/areacli#startCmd` -> `func startCmd() *cobra.Command`
- `plan:internal/areacli#start` -> `func start(hubPath string) error`
- `plan:internal/areacli#superviseCmd` -> `func superviseCmd() *cobra.Command`
- `plan:internal/areacli#execCmd` -> `func execCmd() *cobra.Command`
- `plan:internal/areacli#bootSessionCmd` -> `func bootSessionCmd() *cobra.Command`
- `plan:internal/areacli_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:internal/areacli_test#TestAreaCLI` -> `func TestAreaCLI(t *testing.T)`

**Edit:**
- `cmd/lym#newRoot`

**Uses:**
- `internal/hubregistry#Records.RecordArea`
- `internal/hubgeom#MakeCreelSocketDir`
- `internal/hubgeom#CreelSocketPath`
- `internal/lymtemp#OpenAreaRoot`
- `internal/lymtemp#Root.NewRun`
- `internal/areaengine#Supervise`
- `internal/areaengine#ServeLauncher`
- `internal/areaengine#CheckWrites`
- `internal/areaengine#CheckKernel`
- `internal/areaengine#Proc.HostProcesses`
- `internal/areaengine#Proc.LockHolder`
- `internal/areaengine#Proc.IsAreaHub`
- `internal/areaengine#OpenBeneath`
- `internal/proc#StartScope`
- `cmd/lym#TestRegistration_AllModulesRegistered`

**Intent:** `lym area` (D1), wired in `cmd/lym/main.go`'s `AddCommand` list and named in the root's "Available modules" line (`TestRegistration_AllModulesRegistered`, `TestCLITree_EveryCommand` and `TestCLIForm_EveryCommand` then cover its help forms).
New package `internal/areacli`, whose `doc.go` states each verb and its bound.

Hub resolution: every `lym area` verb but `init` takes its hub from `FindAreaHub`, which walks the canonical cwd's ancestors and answers the first that is an area hub by `Proc.IsAreaHub` of its hub key (its area file exists, or a scope of its area holds a process, D2), reading nothing under the hub;
`init` with no area hub found resolves the hub with `lymcwd.Resolve`, since no area is on yet.
So `lym area stop` (card 13) finds a hub whose area file was removed while a pane lives.

`init`, `show`, `start` and `stop` are host-shell verbs: each refuses when `HostProc().Self()` finds the process inside an area, naming the way forward: run it from a host shell, such as a Konsole window, since the area reaches neither the supervisor's state nor the user bus.
The hidden `exec`, `boot-session` and, later, `attach-client` and `git-credential` serve their own sides as stated below.

- `init` (D2) refuses when the hub is already an area hub, naming the way forward: edit the area file by hand, or run `lym area stop` and remove the file, then `lym area init`; otherwise it writes the file in full once:
  `shortname` from the hub's Bolt shortname record and `repository` from `hubregistry.RepositoryName`, `deploy_branch: main`;
  `read`/`exec`: the system directories (`/usr`, `/bin`, `/lib`, `/lib64`, `/etc`, `/opt`), the Go toolchain (`GOROOT` of the `go` on `PATH`, links resolved), Claude Code's launcher and the directory its target lies in, Codex's `~/.local/bin/codex` link and the releases directory its target lies in (never `~/.codex`), the installed lym's directory, `~/.gitconfig`, `~/.config/git`, `~/.config/lym/machine.json`, each written only when it exists,
  and on `read` each local-directory marketplace `MarketplaceDirs` finds in `~/.claude/plugins/known_marketplaces.json` (D10);
  no `/tmp`, Go-cache or `~/.claude` row, an empty `write` and `connect` list. It refuses a hub holding a local marketplace or install location, through `CheckMarketplaces`, with its way forward.
- `show` prints the kernel's Landlock ABI, every rule `Ruleset` derives with its rights and source, and each hub whose recorded creel socket (machine record and registry) lies outside the granted creel root (D5).
- `start` (D3), in order:
  refuses an area hub with no area file, naming the way forward: `lym area stop`;
  loads the file (`LoadFile`) and checks it: `CheckWrites`, `CheckMarketplaces`, and every `read`, `exec`, `write` and `connect` entry existing, else refused naming the entry and the way forward to create it or drop the row, so the file checks run on any kernel and the launcher never meets a missing rule path;
  checks the kernel (`LandlockABI`, `CheckKernel`);
  with a live supervisor (record pid alive and `Dial` passing) asks `boot` with no worktree and ends;
  with no live supervisor while a scope of the area holds a process, refuses naming `lym area stop`, then `lym area start`, from a host shell;
  refuses, naming the same way forward, while the hub has a host-side process outside the area's scopes:
  a tmux server answering on the host socket `<host tmux dir>/<hub key>` (`HostTmuxServer`), the host tmux dir being `$TMUX_TMPDIR/tmux-<uid>` and `/tmp/tmux-<uid>` when the variable is unset, as tmux itself places it;
  the holder of the hub's creel `daemon.lock` (`LockHolder` of the device and inode of the lock file opened with `OpenBeneath` under the hub root, a link failing the open and refusing the start naming the path);
  or a host lym process (`HostProcesses` sparing the caller and its ancestors);
  creates the creel root and the hub's own creel socket directory (`MakeCreelSocketDir` over `CreelSocketPath` of the host lym temp root and the file's shortname) and removes every socket left in that directory through `OpenBeneath`;
  creates the derived directories the ruleset grants when they are missing: the token directory 0700 (empty until the operator writes the token, D11), the area Slack directory `<area state dir>/slack`, and the area's Go build and module caches under `HubAreaDir`;
  creates the machine record's and the area registry's lock files when missing (D6);
  opens the area root (`OpenAreaRoot`); a refused root, creel root or creel directory fails the start with its path and way forward: remove it, or give it to the user with mode 0700, then `lym area start`;
  records the hub's area-registry entry (`RecordArea`: hub path, the file's shortname and repository, the socket path);
  spawns `lym area supervise --hub <hub>` detached with fd 3 a pipe it holds, logged and reaped, and moves it into `lym-area-<hub key>.scope` with `StartScope`;
  a scope that cannot be made kills the child and refuses the start with the cause and the way forward: run it from a desktop terminal, such as a Konsole window, whose session reaches the user bus;
  then releases the child through the pipe, so no child of the supervisor starts outside its scope;
  and waits, bounded by a named attempt count, for the record and the socket, then asks `boot` with no worktree; a supervisor that never answers refuses naming `lym area stop`, then `lym area start`.
- `supervise` (hidden) builds `SuperviseConfig` host-side through `hostGeometry`, which leaves each of `~/.gitconfig`, `~/.config/git` and `machine.json` empty when it does not exist, and runs `Supervise` after its release byte.
  `exec` (hidden) runs `ServeLauncher`.
  `boot-session <worktree>` (hidden) refuses outside an area (`HostProc().Self()`), naming the way forward: `lym reed attach` from a host shell; inside it runs reed's `EnsureSession` and `SpawnWatchdog` for that worktree, as host-side attach does today, building the engine as `reedCLI.wireLocation` does (`lymcwd.Resolve`, `hubgeom.ReedGeometry`, `reedengine.LoadConfig` and the shuttle engines' `EnvScrub`), since `areacli` cannot import `reedcli`, which imports it (card 16).
Bound: `supervise` and `exec` act only with a supervisor's pipe or socket pair (`exec` refuses otherwise); `boot-session` does inside an area only what any pane can already do; `init` writes only the area file and `start` writes only the creel directories, the token, Slack and cache directories, the lock files, the area root, the registry entry and the area state directory.

`TestMain` runs `gitkit.HermeticGitEnv()` and `tmuxkit.Main`.
`TestAreaCLI`, tier1, over a `hubforge` hub with `XDG_CONFIG_HOME`, `XDG_STATE_HOME` and `HOME` in temp directories and a built lym (`lymbin.Build`), subtests:
`init` writes `deploy_branch: main` and no `/tmp`, Go-cache or `~/.claude` row (D2);
a `known_marketplaces.json` naming a directory inside the hub refuses `init` and `start`, naming the way forward;
`start` with a `write` row on `~` refuses, showing that `start` runs `CheckWrites` (the other D2 rows are `TestCheckWrites`'), and with a missing `connect` entry refuses naming it (D5);
on a kernel below ABI 9, `start` of a valid file refuses naming Landlock ABI 9 and Linux 7.1 (D3, D15), and starts no supervisor; on ABI 9 or later that subtest skips, since `TestArea` boots there.
No tier0 test is added.

**ImpactSummary:** New CLI module plus one AddCommand line and the module list in newRoot; no existing verb changes.
