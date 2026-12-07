```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes, step by step, with concrete inputs including empty and failure cases.

**Per function, the case run and the verdict:**
- `ExpandGrantPath`: ran `~`, `/dev/tty`, `{area}x/y`, `~u/.ssh`, `""`, and `~/../../etc/x`, which cleans to `/etc/x`. **Correct.**
- `checkGrant`: ran a path grant with no access, an unknown access, a relative path, a `shell_rc` with an empty history, an `env_keep` naming `GH_TOKEN`, and an unknown kind. All are refused. **Correct.**
- `checkGrantPath`: uses stand-in places and catches a relative or empty path. **Correct.**
- `resolvePathGrants`:
  - A missing path is skipped. **Correct.**
  - `~/.ssh/*.pub` with no match yields no rule; a bad pattern like `[` errors at start. **Correct.**
  - A match that is a symlink is stat'ed through to its target. **Wrong**, see F1.
  - Any `os.Stat` error is swallowed, `EACCES` included. This fails safe (no rule), so it is not a finding.
- `GrantAccess`, `PathGrant.Writes`, `PathGrant.Executes`: `read+write+ioctl` on a file reduces to write_file, read_file, truncate and ioctl_dev. **Correct.**
- `GrantsOf` with an empty or nil map gives nil. `KeptNames` sorts and removes duplicates. **Correct.**
- `AreaPath`:
  - A host PATH with a relative entry, a duplicate and a trailing slash. **Correct.**
  - A host PATH where no directory matches an execute row returns `""`. **Wrong**, see F3.
  - A PATH directory that only holds a single-file execute row is kept. **Wrong against its doc**, see F4.
- `areaPathOf`, `shellRCOf`: with no grant both return `""`. **Correct.**
- `ShellRC`: a prompt and PATH containing `'` are quoted correctly. An empty path writes no PATH line. **Correct.**
- `writeShellRC`:
  - With no `shell_rc` grant it is a no-op.
  - With two such grants it takes the first by sorted name.
  - A failed `mkdirBeneath` or `replaceBeneath` returns an error with a way forward.
  - The rc path lies under the hub, so `filepath.Rel` works.
  - **Correct.**
- `start`'s machine id step: with the grant, `EnsureIdentity` runs before the geometry is gathered, so the machine record exists when its read grant resolves; its error is wrapped and returned. Without the grant it is skipped. **Correct.**
- `prepareStart`: an rc write failure returns before the hub is recorded in the registry. Nothing is left half-written. **Correct.**
- `hostInputs`: non-writing grants become host inputs. A read grant on `~/.gitconfig` makes a later write row on it fail. **Correct.**
- `CheckWrites`:
  - A write grant on `~/.gitconfig` is refused. **Correct.**
  - A write grant on a symlink under the hub is checked by its link path, not its target. **Wrong**, see F1.
  - A write grant on any device file is exempt. **Too broad**, see F2.
- `Ruleset`: config grants are appended last with source `config`, and file grants lose the directory-only rights. **Correct.**
- `Env`:
  - With `KeptNames` nil, no `LYM_` variable is kept. **Correct.**
  - A PATH replacement applies only when the host sets PATH. **Correct.**
  - When the area's PATH is `""`, the host PATH is kept (see F3).
  - `LYM_AREA_SHELL_RC` is appended after the kept variables, so the later value wins even if an `env_keep` names it. **Correct.**
- `keepsInArea`: matches by exact name. **Correct.**
- `HubConfig`, `Enabled`: on error, `Enabled` returns false plus the error, and boot refuses (`internal/hubgeom/areaboot.go:41`). **Correct**, fails closed.
- `LoadConfig`: refuses a bad grant and names `area.grants.&lt;name&gt;`. A typo in a field name leaves a required field empty, which is refused. **Correct.**
- `writeSwitch` via `SetSparse`:
  - An absent file is written with only `enabled`.
  - An existing file keeps its other keys.
  - **Correct.**
- `shellStartLine`:
  - bash with an rc file starts with `--rcfile`, the path quoted.
  - bash with no rc file starts with `--norc`.
  - zsh and fish take their own no-startup flag; `sh` starts bare.
  - Outside an area the shell starts bare.
  - **Correct.**
- `serverSpawnArgv` and `paneShellLine`: in an area, the process that builds the line is lym inside the area after `BootArea` (`lifecycle.go:476-487`). That process carries `LYM_AREA_SHELL_RC` from `Env`, so the first pane gets `--rcfile`. **Correct.**
- `shellOptionArgvs` with an empty shell path yields no pins. **Correct.**

**Findings**

F1 — BLOCKING, design. Location: `internal/areaengine/ruleset.go` `CheckWrites`, and `internal/areacli/geometry.go` `resolvePathGrants`.
A config write grant on a symbolic link passes the host-input check, yet Landlock grants write on the link's target.
- `resolvePathGrants` keeps the unresolved match as `PathGrant.Path` and sets `Device` from `os.Stat`, which follows links (`geometry.go:342-351` of the diff).
- `CheckWrites` compares that unresolved path against `HostInputs` (`ruleset.go`, the `geom.Grants` loop in the diff).
- The ruleset opens each rule's path with `unix.Open(rule.Path, unix.O_PATH|unix.O_CLOEXEC, 0)`, which has no `O_NOFOLLOW` and so follows links (`internal/areaengine/restrict_linux.go:145`).
- Agents inside the area can write both the hub's `area.yaml` (`docs/area-contract.md` says so in the diff) and any file under the hub.
- So an agent can add `{kind: path, path: &lt;hub&gt;/x, access: [write]}`, with `x` a symlink to `~/.bashrc`. The link lies inside the hub root, which is not a host input, so the check passes. At the operator's next `lym area start` the area gets write on `~/.bashrc`, a host input.
- This breaks the invariant `CheckWrites` exists for. The fix is to resolve each grant path (`filepath.EvalSymlinks`) before the check, the `Device` test and the rule, or refuse a grant whose path is a link.

F2 — MEDIUM, design. Location: `internal/areaengine/ruleset.go` `CheckWrites` (`grant.Writes() &amp;&amp; !grant.Device`); `internal/areacli/geometry.go` `resolvePathGrants` (`Device: info.Mode()&amp;fs.ModeDevice != 0`).
The device exemption covers every device file, not only terminals and sinks.
- `fs.ModeDevice` is set for block devices and for every character device.
- So a hub-added write grant on any device the user can open passes the host-input check: `/dev/kvm`, `/dev/fuse`, `/dev/uinput` (which can inject keystrokes into the host session), or a disk where the user is in the `disk` group.
- The exemption's own doc says each exempt grant "names a terminal or a sink, no file a program outside the area reads" (`ruleset.go`, `CheckWrites` doc), and these devices are neither.
- The fix is to narrow the exemption to `/dev/tty` and pty devices, for example `ModeCharDevice` plus a path allow-list.

F3 — LOW, design. Location: `internal/areacli/geometry.go` `areaPathOf`; `internal/areaengine/env.go` `Env` (`roots.Path != ""`); `internal/areaengine/grants.go` `ShellRC`.
An empty result from `AreaPath` means two different things.
- When the `path_from_exec` grant is present but no host PATH directory matches an execute row, `AreaPath` returns `""`.
- `Env` reads `""` as "no grant" and keeps the host's full PATH, and `ShellRC` writes no PATH line.
- So the area falls back to the host PATH, the opposite of what the grant asks.

F4 — LOW, design. Location: `internal/areaengine/grants.go` `AreaPath` (`within(row, dir)`).
A PATH directory that only holds an execute row is kept even when that row is a single file.
- For example, an execute row `/usr/bin/tmux` keeps `/usr/bin` on PATH, though only `tmux` may run there.
- Every other program found in `/usr/bin` then fails at exec.
- This contradicts the doc's own claim: "a program lookup never walks a folder whose programs would fail to start" (`docs/area-contract.md`, `AreaPath` doc).

Outside this lens: Selvage's split pane still starts the bare configured shell (`internal/reedengine/selvagepane.go:134`). That line is unchanged by the diff, but the pane is a later area pane started without the rc file.

I created no throwaway repositories.

Tool calls:
1. grep of `O_PATH` in `internal/areaengine` and `internal/hubgeom/areaboot.go` lines 30-60 and 92-120: how Landlock opens rule paths and how an `Enabled` error is handled; the manifest held neither.
2. grep of the `serverSpawnArgv` and `BootArea` sites, `AttachArgv` callers and `bootThroughSupervisor`: which process builds the first pane's shell line in an area.
3. `internal/reedengine/lifecycle.go` lines 470-500 and the supervisor's boot verb: to confirm the first pane's line is built by lym inside the area after `BootArea`.
