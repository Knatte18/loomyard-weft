---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: docs/area-contract.md now names the key `area.grants` in full.
  - id: F2
    status: resolved
    answer: The Selvage split passes e.paneShellLine(e.cfg.Shell), so it starts bash with the area's --rcfile line, as the first pane and the default-command pin do.
  - id: F3
    status: resolved
    answer: resolvePathGrants resolves each match with filepath.EvalSymlinks; Path is the target that Ruleset and CheckWrites both use, and Named keeps the link's own place for hostInputs and the PATH cut.
  - id: F4
    status: resolved
    answer: The overview's area paragraph drops the derived known_hosts read, names area.grants and the template's defaults, and says bash starts with --rcfile while zsh and fish take their skip flags.
  - id: F5
    status: resolved
    answer: TestAreaCLI writes a sparse file, adds the grant hub-own, and asserts after the switch write that the file holds hub-own and no dev-tty.
  - id: F6
    status: resolved
    answer: isTerminalOrSink marks only a character device that is /dev/tty, /dev/ptmx, /dev/null or lies in /dev/pts; the CheckWrites doc, the PathGrant.Device doc and the area contract name the same set.
  - id: F7
    status: resolved
    answer: AreaPath answers os.DevNull when no directory survives, so Env and the rc file both set PATH to /dev/null instead of keeping the host's PATH.
  - id: F8
    status: resolved
    answer: The AreaPath doc, the GrantKindPathFromExec doc, the template comment and the area contract all say a kept directory lies within an execute grant or holds one.
  - id: F9
    status: resolved
    answer: The area contract says any other LYM_ variable, LYM_REED_TMUX_CONF among them, reaches the area only through a hub's env_keep grant.
  - id: F10
    status: resolved
    answer: The shellStartLine doc says zsh and fish take no prompt and no history file of the area's.
  - id: F11
    status: resolved
    answer: TestArea's start step asserts machine.json holds no id before `lym area start`, and no host verb between the start and the later check calls EnsureIdentity.
  - id: F12
    status: resolved
    answer: The areaengine package doc says the defaults grant read, write and ioctl on /dev/tty.
---

This round finds no new BLOCKING defect on the changed hunks, and every prior finding is resolved.
`lym gate test ./internal/areaengine` passed at tier0 (218 passed, 0 failed, 2 skipped).

## Focus directives, each settled

- **Shell start line in a closed area.**
  Every reed site that names a pane's shell now goes through `paneShellLine`:
  the first pane in `serverSpawnArgv` (`spawnargv.go`), the session's `default-command` pin in `pinGeometryOptionsLocked`,
  and the Selvage split in `selvagepane.go`.
  `spawn.go`'s plain `split-window` passes no command, so it takes the pinned `default-command`.
  `newWindowLocked` runs a strand's launch argv, not a shell.
  The only other `new-session` call, `lifecycle.go:486`, reuses the `serverSpawnArgv` slice.
  The reedengine package doc's claim that every pane, the first included, starts with none of the host's startup files therefore holds.
- **CheckWrites and symbolic links.**
  `resolvePathGrants` puts the `EvalSymlinks` target in `PathGrant.Path`.
  `Ruleset` adds that same path, and `CheckWrites` judges it, so the check and Landlock see the same file.
  `isTerminalOrSink` needs a character device that is `/dev/tty`, `/dev/ptmx` or `/dev/null`, or that lies directly in `/dev/pts`.
  That matches the `CheckWrites` doc ("a config grant the geometry marks as such a device"), the `Device` field doc and the area contract's list.
- **Empty PATH cut.**
  `AreaPath` answers `/dev/null`.
  `areaPathOf` hands that value to both `EnvRoots.Path` (in `supervise`) and `ShellRC` (in `writeShellRC`).
  `spawnSupervisor` sets no `cmd.Env`, so the supervisor reads the same host `PATH` that `start` used for the rc file.
  With no `path_from_exec` grant, `areaPathOf` answers empty, and the host's `PATH` is kept, as the docs say.
- **Docs against code.**
  `docs/area-contract.md`, the overview's area paragraph, the areaengine package doc and the `AreaPath` doc each give the key as `area.grants`.
  They describe the resolved-target rule, the device set, the `/dev/null` cut, the dropped `LYM_` variables and the bash-only `--rcfile` start the way the code implements them.
- **Tests that would fail.**
  The switch-write step in `TestAreaCLI` fails in two cases: if `writeSwitch` went back to `SetValues` over the template, since `dev-tty` would appear, or if it dropped the hub's grants, since `hub-own` would vanish.
  `TestArea` asserts that no id exists before the start and that one exists after it.
  No host verb runs between the start and that check, and nothing inside the area may write `{lym_config}`.
  So the check fails if the start stops writing the id.

## Rejected

- The fix round's edit to `internal/areacli/geometry.go` left the typo `userDirsRunByTheDesktopare` in a doc comment.
  It is a NIT, and an incremental round raises only BLOCKING findings, so this review does not raise it.
- `docs/area-contract.md` writes a grant's fields (`kind`, `access`, `path`, `prompt`, `history`, `names`) bare, not as `area.grants.<name>.<field>`.
  Those lines are unchanged since round 1, which reviewed them, so they fall outside this incremental round's changed hunks.
