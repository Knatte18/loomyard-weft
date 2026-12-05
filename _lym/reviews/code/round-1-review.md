---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/areacli/hostexits.go:26
    summary: The names of the reed attach host form, its flags --hub, --hub-key and --worktree and the words reed and attach, are declared twice, once in areacli and once in reedcli, against PATTERN-code-conventions' named-constant rule
    fix: "In internal/areacli/hostexits.go replace the unexported reedCommand, attachVerb and hubKeyFlag with exported constants declared once, such as HostAttachHubFlag = \"hub\", HostAttachHubKeyFlag = \"hub-key\" and HostAttachWorktreeFlag = \"worktree\", and use them in openHostWindow's attach argv in place of hubFlag, hubKeyFlag and worktreeFlag (areacli's own hubFlag and worktreeFlag stay for its own verbs). In internal/reedcli/areaattach.go:20-22 define hubFlag, hubKeyFlag and worktreeFlag as areacli.HostAttachHubFlag, areacli.HostAttachHubKeyFlag and areacli.HostAttachWorktreeFlag; reedcli already imports areacli there, so no import cycle arises. Do the same for the verb words: export the reed command and attach verb names from areacli, such as HostAttachCommand = \"reed\" and HostAttachVerb = \"attach\", and use HostAttachVerb in reedcli's attachCmd Use and in the pre-run's two cmd.Name() == \"attach\" checks in internal/reedcli/cli.go."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/areacli/deploygit.go:171
    summary: runDeployCommand judges a list-valued variable such as PATH as one path, so PATH=/usr/bin:<hub>/bin keeps the area-written <hub>/bin on the host deploy's PATH, and PATH=<hub>/bin:/usr/bin drops the host's whole PATH
    fix: "In runDeployCommand, split each variable's value on os.PathListSeparator, drop every element that is an absolute path isWithin hubPath, and rebuild the value from the rest; drop the variable only when no element is left. Keep single-path variables working as today. In internal/areacli/area_test.go's hostDeploy, set one more variable whose value is a list with a host element first and an element under the hub second, write it from the deploy command into the marker, and assert the marker holds only the host element."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1057
    summary: The overview's area entry still lists neither lym area deploy nor the hidden place-window, names only boot, attach-scope, cap-memory, kill-scope and slack-relay as served verbs, and says the Land row skips the deploy for a hand deploy
    fix: "In docs/overview.md's area entry, add deploy to the operator verbs and place-window to the hidden ones, add window, hibernate and deploy to the served-verb list, and replace the sentence on the Land row's skip with one saying that inside an area batten's Land row records the landed commit as a pending deploy through the supervisor and posts a notice naming lym area deploy, which the operator runs from a host shell."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/areacli/hostexits.go:41
    summary: The record's two tier3 criteria on the window verb, a name with ; or = reaching neither Konsole's nor the placement child's arguments and a placement child that never runs the hub desktop config's script and writes nothing under the hub root, have no test, so openHostWindow and placeHostWindow are untested
    fix: "Add a tier3 subtest in internal/areacli (beside TestArea's HostExitsTakeNoCommandFromTheArea, or a test of its own with tiergate.Require(t, 3)) that asks the window verb for a worktree named a;b=c under the hub root, with the hub's desktop config naming a marker-writing script, and asserts: the started Konsole's and place-window's argv, read from /proc/<pid>/cmdline, carry the title abc and no ; or =; the script's marker is absent; and no file under the hub root changed. Unverified: whether the repository holds a kit for a tier3 desktop session; if none exists, keep the test at tier3 with a skip naming the missing desktop session."
  - id: F5
    severity: LOW
    class: scope
    origin: handler
    location: internal/areacli/area_test.go#TestArea
    summary: "Two tier1 criteria of the record are not exercised: lym ide inside an area refusing with its reason, and lym hibernate request inside an area reaching systemctl hibernate only through the verb; the test calls the probe's HibernateFromInside, not lym hibernate request"
    fix: "In TestArea's HostExitsTakeNoCommandFromTheArea subtest, run lym hibernate request from inside the area instead of the hibernate probe, keeping the fake systemctl's seccomp check, and run one lym ide subcommand from inside the area asserting the refusal names VS Code and the repositories the area writes. Unverified: the rig helper that runs a lym verb inside the area; reuse the one the subtest's probes go through."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/areacli/area_test.go#TestArea
    summary: No test pins that a pending commit a landing records while the deploy command runs survives deployPending's final record update, so a break would silently drop that pending deploy
    fix: "In TestArea's DeployRunsTheOperatorsCommandFromItsOwnClone, make the deploy command of the confirmed run also record a newer commit as pending, by calling the deploy probe or writing the deploy record through areaengine.UpdateDeployRecord from the command, then assert the record afterwards holds Deployed equal to the deployed commit and Pending equal to the newer one."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/deploygit.go:111
    summary: holdsCommit reads every git error as not held, so a broken deploy clone is reported as a commit off the branch with the wait-or-drop way forward, and a merge-base failure other than exit 1 returns with no way forward
    fix: "In holdsCommit, read only cat-file's exit for a missing object (exit 1 with no other failure) as not held and return any other git error through the same wrapping gitIn uses, so it names removing the deploy-clone directory. In commitOnDeployBranch, wrap a merge-base error other than exit 1 the same way."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/hostexits.go:58
    summary: When Konsole has started and only the placement child fails to start, openHostWindow returns an error and the window verb answers that the window did not open, though it is open and attaching
    fix: "In openHostWindow, log a failure to start the placement child with logger.Warn, naming the worktree and Konsole's pid, and return nil, since the window is open; keep returning the error when Konsole itself fails to start."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/areaattach.go:83
    summary: The direct-child check in windowFromInside can never fail, since WorktreePath is HubPath joined with the one-element WorktreeName, so its refusal is unreachable
    fix: "Delete the filepath.Dir(location.WorktreePath()) != location.HubPath check and its refusal from windowFromInside; the supervisor's OpenWorktree is the check that holds."
  - id: F10
    severity: NIT
    class: consistency
    origin: handler
    location: internal/areaengine/client_linux_test.go:141
    summary: "The renamed failure message reads refusal =%q, with the space before = moved after it"
    fix: "Change the format string to \"Call(no-such-verb) refusal = %q; want it to name %q\"."
---

### [BLOCKING] The reed attach host form's names are declared in two packages

**Location:** `internal/areacli/hostexits.go:26`

**Issue:** `areacli` builds the window's argv `lym reed attach --hub … --hub-key … --worktree …` from its own constants `reedCommand`, `attachVerb`, `hubKeyFlag`, and its own `hubFlag` and `worktreeFlag`, which name its own verbs' flags.
`reedcli/areaattach.go:20-22` declares the same three flag names again for the verb that parses them.
`PATTERN-code-conventions` asks for one named constant, declared once and referenced everywhere.
A rename on either side compiles, and every window the supervisor opens then fails at the attach's flag parse.

### [MEDIUM] The deploy's environment filter treats a path list as one path

**Location:** `internal/areacli/deploygit.go:171`

**Issue:** `isWithin` runs on the whole value.
For `PATH=/usr/bin:<hub>/bin` the relative path starts `../`, so the variable is kept with its hub element.
`PATH=<hub>/bin:/usr/bin` drops the host's PATH whole.
D13 asks for the host's toolchain, never the area's, and an area-written directory on the host deploy's PATH breaks that.

### [MEDIUM] docs/overview.md's area entry describes the state before this change

**Location:** `docs/overview.md:1057`

**Issue:** Lines 1059-1060 list the area verbs without `deploy` and `place-window`.
Line 1068 lists the supervisor's verbs without `window`, `hibernate` and `deploy`.
Lines 1069-1070 say the Land row skips the deploy and that the operator deploys by hand.

### [MEDIUM] The window verb's host side has no test

**Location:** `internal/areacli/hostexits.go:41`

**Issue:** The record's acceptance criteria ask for two tier3 tests: one of the title and arguments `openHostWindow` hands Konsole and the placement child, and one showing that the placement child never runs the hub's desktop script and writes nothing under the hub root.
The summary says neither is automated.
`TestHostExitInputs` pins `WindowTitle`, but nothing pins that `openHostWindow` and `placeHostWindow` use only the name and that title.

### [LOW] The ide and hibernate criteria are not exercised end to end

**Location:** `internal/areacli/area_test.go#TestArea`

**Issue:** The criteria name `lym ide` refusing inside an area and `lym hibernate request` reaching `systemctl hibernate` only through the verb.
The diff tests the verb through the probe's client and has no test of either CLI path.

### [LOW] A landing's pending commit recorded mid-deploy has no test

**Location:** `internal/areacli/area_test.go#TestArea`

**Issue:** `deployPending` keeps a newer pending commit (`deploy.go:170`), but the deploy subtest asserts only the case where no landing came in between.

### [LOW] holdsCommit misreports a broken clone

**Location:** `internal/areacli/deploygit.go:111`

**Issue:** Any `*gitexec.GitError` reads as not held.
The operator is then told to wait for the push or drop the deploy, when the clone needs removing.

### [LOW] The window verb reports an open window as failed

**Location:** `internal/areacli/hostexits.go:58`

**Issue:** An error from starting `place-window` after Konsole started reaches `supervisor.window`, which refuses with "open a window … failed".
The caller may open a second window.

### [NIT] An unreachable check in windowFromInside

**Location:** `internal/reedcli/areaattach.go:83`

**Issue:** `WorktreePath()` is `Join(HubPath, WorktreeName)`, so its parent is always `HubPath`.

### [NIT] A misplaced space in a test message

**Location:** `internal/areaengine/client_linux_test.go:141`

**Issue:** The message reads `refusal =%q`, unlike the other failure messages.

## Rejected

- Routing `lym reed window` in `internal/reedcli/window.go` instead of `internal/termwindow/termwindow.go`: the board entry asks only that `lym reed window` route to the verb, and the summary names where it lives.
- `internal/machinecli/cli.go:134` opening a window without the verb: `lym machine` runs from a host shell, and the board entry names only `lym reed window`.
- No window-watch run-process record: no window-watch process exists in the placement flow, and the child registers its own record.
- Konsole started without `--workdir`, so the host attach could start with its working directory under the hub: `cmd/lym/main.go`'s `checkAreaHub` runs before every verb and refuses or confines a process outside an area whose working directory lies under an area hub, and the attach reads no cwd before `ChdirWorktree`.
- The criteria name tier1 while the area tests run in `TestArea` at tier2: an area needs a real tmux server, so tier2 is the lowest tier that fits.
