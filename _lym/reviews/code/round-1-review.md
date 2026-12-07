---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: docs/area-contract.md:62
    summary: The grant-list section names the config key as a bare `grants` instead of its full name area.grants, which PATTERN-config-key-names requires in a doc.
    fix: "In docs/area-contract.md line 62, replace \"`grants` in the hub-wide config file `area.yaml`.\" with \"`area.grants`, in the hub-wide config file `area.yaml`.\" so the key is named in full as `<module>.<dotted path>`."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/reedengine/selvagepane.go:134
    summary: In a closed area the Selvage pane still starts the configured shell bare through an explicit split-window command, so its bash reads the host ~/.bashrc and gets no area prompt or HISTFILE, against default 1 and the new reedengine doc's claim of every pane.
    fix: "In internal/reedengine/selvagepane.go, pass `e.paneShellLine(e.cfg.Shell)` instead of `e.cfg.Shell` to `splitSelvagePaneAtBottomLocked` (line 134), and rewrite the comment on line 132 to say the Selvage split starts the shell with the same line a pane of the session takes, the area's rc file included. paneShellLine is a method of *Engine in the same package (windowsize.go). Add a row to the existing TestPinGeometryOptionsLocked or TestServerSpawnArgv table only if a Selvage argv assertion already exists there; unverified which test reaches the Selvage split argv."
    origin: lens:code-affected-set
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/areacli/geometry.go#resolvePathGrants
    summary: A config write grant whose path is a symbolic link passes CheckWrites by its link path, while Landlock grants write on the link's target, so a link under the hub to a host input such as ~/.bashrc slips past the host-input check.
    fix: "In internal/areacli/geometry.go resolvePathGrants, resolve each match with filepath.EvalSymlinks before the os.Stat, and skip a match that does not resolve; use the resolved path as PathGrant.Path, so CheckWrites, hostInputs, the Device test and the ruleset all see the target. Add one row to TestCheckWrites only if the check itself changes; the resolution lives in areacli, so the pin is a row in the existing TestArea step APaneStartsFromTheAreasShellAndTakesTheGrantList or none."
    origin: lens:code-correctness
  - id: F4
    severity: MEDIUM
    class: consistency
    location: docs/overview.md:1099
    summary: The overview's area paragraph still says lym derives read on ~/.ssh/known_hosts and that a pane's shell starts with its skip-startup-file flag, and never mentions the grant list area.grants.
    fix: "In docs/overview.md lines 1099-1105, say that what the area reaches outside the hub beyond lym's own layout comes from the grant list `area.grants` in the hub-wide `area.yaml`, whose template holds the defaults and to which a hub adds grants by name; drop `read on ~/.ssh/known_hosts` from the derived grants; and say a pane's bash starts from the area's own rc file with `--rcfile`, while zsh and fish start with their flag that skips the startup file."
    origin: lens:code-affected-set
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/areacli/cli_test.go:247
    summary: No test pins that the host-shell switch write keeps a hub's own grants and writes none of the template's, the behaviour the SetValues-to-SetSparse change exists for.
    fix: "In internal/areacli/cli_test.go, step TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub, call h.addHubGrant with one path grant before the switch write, then assert the file after the write still holds that grant's name and holds no default grant name such as dev-tty. Unverified that the step's hub value is the areaHub addHubGrant is a method of; read the step's setup first."
    origin: lens:code-tests
  - id: F6
    severity: LOW
    class: design
    location: internal/areacli/geometry.go#resolvePathGrants
    summary: The CheckWrites device exemption covers every block and character device, not only the terminals and sinks its doc names, so a hub write grant on a device such as /dev/uinput or /dev/kvm passes the host-input check.
    fix: "In internal/areacli/geometry.go resolvePathGrants, set PathGrant.Device only for a character device (info.Mode()&fs.ModeCharDevice != 0) whose path is /dev/tty or lies under /dev/pts; every other device grant stays subject to CheckWrites, which refuses it because /dev is a host input. Rename nothing else."
    origin: lens:code-correctness
  - id: F7
    severity: LOW
    class: design
    location: internal/areacli/geometry.go#areaPathOf
    summary: With a path_from_exec grant and no host PATH directory under an execute row, AreaPath returns empty, which Env and ShellRC read as no grant, so the area keeps the host's whole PATH.
    fix: "Make areaPathOf answer whether the grant applies apart from the path: return (path string, set bool), pass set through EnvRoots as a new field or make Env replace PATH whenever roots names it set, and have writeShellRC write the PATH line whenever the grant is present, an empty PATH included. Keep the empty-means-host behaviour only for the no-grant case."
    origin: lens:code-correctness
  - id: F8
    severity: LOW
    class: consistency
    location: internal/areaengine/grants.go:231
    summary: AreaPath keeps a PATH directory that holds a single-file execute row, as the test pins for ~/.local/bin/claude, yet its doc and docs/area-contract.md say a program lookup never walks a folder whose programs would fail to start.
    fix: "Correct the wording, not the code: in the AreaPath doc comment and in docs/area-contract.md's path_from_exec bullet, say a directory is kept when it lies within an execute row or holds one, so a lookup there may find a program the area cannot run beside the one it may."
    origin: lens:code-correctness
  - id: F9
    severity: LOW
    class: consistency
    location: internal/reedengine/template_posix.yaml:12
    summary: reed.tmux_conf reads LYM_REED_TMUX_CONF, which the template tells the operator to set in the shell profile, but an area hub now drops every LYM_ variable no env_keep grant names, and neither the template nor the area contract says so.
    fix: "In docs/area-contract.md, after the sentence listing the kept LYM_LOG_LEVEL and LYM_TRACE, add that any other LYM_ variable, LYM_REED_TMUX_CONF among them, reaches the area only through an env_keep grant the hub adds."
    origin: lens:code-affected-set
  - id: F10
    severity: LOW
    class: scope
    location: internal/reedengine/windowsize.go#shellStartLine
    summary: Default 1's prompt and HISTFILE reach only bash; a zsh or fish area shell starts with no rc file, so it shows no (area) prompt and keeps no history under the hub's area directory.
    fix: "Either give zsh the area's rc through ZDOTDIR pointing at a directory under the hub's area directory that holds a .zshrc written beside the bashrc, or keep bash-only and state in the shellStartLine doc that zsh and fish take no prompt or history of the area's; docs/area-contract.md already says so."
    origin: lens:code-scope
  - id: F11
    severity: LOW
    class: design
    location: internal/areacli/area_test.go:759
    summary: The machine-id assertion checks only that machine.json holds an id after the start, which an earlier verb of the rig may already have written, so it may not fail when the start's EnsureIdentity step is removed.
    fix: "In the step APaneStartsFromTheAreasShellAndTakesTheGrantList, or before the start in TestArea, assert that machine.json under rig.configDir holds no id before `lym area start` runs, so the later check can only pass through the start. Unverified which earlier rig step, if any, writes the id."
    origin: lens:code-tests
  - id: F12
    severity: NIT
    class: consistency
    location: internal/areaengine/doc.go:40
    summary: The package doc says the defaults grant read on the caller's terminal /dev/tty, while the default grants read, write and ioctl on it.
    fix: "In internal/areaengine/doc.go line 40, write: They also grant read on the machine record, read, write and ioctl on the caller's terminal `/dev/tty`, and connect on every hub's creel socket."
    origin: handler
---

### [BLOCKING] The grant-list section names its config key by a short name

**Location:** `docs/area-contract.md:62`
**Issue:** The new section opens "`grants` in the hub-wide config file `area.yaml`".
`PATTERN-config-key-names` requires a doc that names a config key to name it in full, `<module>.<dotted path>`, here `area.grants`.
Every other new mention in the diff (`areaengine/doc.go`, `pattern/`, the survey outcome) uses the full name.

### [MEDIUM] The Selvage pane in an area still starts the bare shell

**Location:** `internal/reedengine/selvagepane.go:134`
**Issue:** `splitSelvagePaneAtBottomLocked(live, e.cfg.Shell)` hands the shell to `split-window` as its command (`selvagepane.go:203-207`), which bypasses the `default-command` pin the diff sets.
tmux runs it through `sh -c`, so an interactive bash reads the host `~/.bashrc`, which the area denies: the denial default 1 removes.
The new `reedengine/doc.go` text says every pane's shell starts with none of the host's startup files, and the comment at line 132 now misdescribes the first pane's command.
Three lenses found this independently.

### [MEDIUM] A write grant through a symbolic link escapes the host-input check

**Location:** `internal/areacli/geometry.go#resolvePathGrants`
**Issue:** `resolvePathGrants` keeps the unresolved match as the grant's path, and `CheckWrites` compares that path with the host inputs.
The ruleset opens rule paths with `O_PATH` and no `O_NOFOLLOW` (`restrict_linux.go:145`, per the lens), so Landlock grants the target.
A link under the hub naming `~/.bashrc` passes the check and becomes a write grant on a host input.
Held at MEDIUM, not BLOCKING: agents who can plant this can also turn `area.enabled` off in the same agent-writable file, so this widens no reach the design does not already give them at the operator's next start.
It still defeats the invariant `CheckWrites` is documented to hold.

### [MEDIUM] The overview's area paragraph describes the old derived grants

**Location:** `docs/overview.md:1099`
**Issue:** It says lym derives read on `~/.ssh/known_hosts`, which is now a default of `area.grants`.
It also says a pane's shell starts with the flag that skips its startup file, while bash now starts from the area's rc file.
The grant list is not mentioned, and the diff changed only the tree line at 424.

### [MEDIUM] No test pins the sparse switch write

**Location:** `internal/areacli/cli_test.go:247`
**Issue:** The step asserts only that `enabled: false` appears.
A regression back to a full-template write would freeze the template's grants into every hub's file, and a write that dropped hub keys would lose the hub's own grants; no test fails on either.

### [LOW] The device exemption covers every device

**Location:** `internal/areacli/geometry.go#resolvePathGrants`
**Issue:** `Device` is set from `fs.ModeDevice`, true for any block or character device, and `CheckWrites` skips every such grant.
The `CheckWrites` doc limits the exemption to terminals and sinks.
LOW because a grant on such a device still needs the user's own permission on it, and the hub owner chooses the grant.

### [LOW] An empty area PATH falls back to the host's

**Location:** `internal/areacli/geometry.go#areaPathOf`
**Issue:** Empty means both "no grant" and "no directory survives the cut", so a grant that cuts everything keeps the whole host PATH.
LOW because `lym area init` always writes the lym and Go toolchain directories as execute rows, so the empty cut is rare.

### [LOW] AreaPath's doc overstates what the cut guarantees

**Location:** `internal/areaengine/grants.go:231`
**Issue:** A directory that holds a single-file execute row is kept by design (the test keeps `~/.local/bin` for `claude`), so a lookup there can find programs that fail at exec, against the doc's "never".

### [LOW] LYM_REED_TMUX_CONF no longer reaches an area hub

**Location:** `internal/reedengine/template_posix.yaml:12`
**Issue:** Before the change every `LYM_*` variable reached the area; now only `LYM_LOG_LEVEL` and `LYM_TRACE` do by default.
This is the variable the focus asked for: lym inside reads it to resolve `reed.tmux_conf`, and the template tells the operator to set it in the shell profile.
A host-side tmux config under the home folder is unreadable inside the area anyway, so the drop is reasonable, but nothing tells the operator.

### [LOW] Default 1 reaches bash alone

**Location:** `internal/reedengine/windowsize.go#shellStartLine`
**Issue:** zsh and fish start with their skip flag and no rc file, so they get the area's `PATH` from the environment but no prompt or history file.
`docs/area-contract.md` states the narrowing.

### [LOW] The machine-id assertion may pass without the start's write

**Location:** `internal/areacli/area_test.go:759`
**Issue:** The check reads `machine.json` after the start, without first showing that it held no id.
Several verbs call `EnsureIdentity`; whether one ran earlier in the rig was not confirmed.

### [NIT] The package doc reads /dev/tty as a read grant

**Location:** `internal/areaengine/doc.go:40`
**Issue:** The sentence groups `/dev/tty` under "read", while the template grants read, write and ioctl.

## Rejected

- The grant list is agent-writable, so a hub grant can give the area read on a private key or connect on the session bus at the operator's next start: not raised, since the operator decision lets each hub extend the list, and the same file's `area.enabled` already lets agents drop the area entirely at that start; the change description names this.
- The creel grant reaches every hub's socket, not only approved hubs: not a defect; it is the connect the creel root had before as a derived rule, and each receiving hub enforces approval through `creel.trusted_hubs`.
- The rc file's path under the hub's area directory is named in `areaengine`, not `lymdirs`: `PATTERN-lym-files` reserves to `lymdirs` the naming of `_lym` and `.lym`, and the area directory itself is `lymdirs.AreaDirName`; the area's Go cache names already sit outside `lymdirs` the same way.
- The correctness lens's BLOCKING severity for the symbolic-link bypass: lowered to MEDIUM as F3 explains.

Verdicts on the focus questions the findings do not cover:
a hub's `area.yaml` adds a grant by name without restating the defaults (per-name map, `TestGrants` and `TestArea`);
a name collision replaces the default, a malformed or unknown grant fails the load naming it, and a missing path gets no rule;
the `~/.ssh/*.pub` glob grants no private key unless a `.pub` name is itself a link to one;
the machine id is written on the host before the geometry is gathered, and its failure stops the start with a wrapped error;
the rc path and PATH are quoted with `shell.Posix`;
the one broad tmux-tier step is present and default 4 has no entry or placeholder;
the `Root-Cause:` trailer names the defect, the `two-way` door holds since the new key is ignored with a warning by an older binary, and no assertion in `ruleset_test.go`, `env_test.go` or `windowsize_test.go` is loosened beyond the moved rows.
