```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function or branch the diff adds or changes with one concrete case.

**Per function or branch: the case I ran, and the verdict**
- `launch.args`: user nil, two masks, one read-only path, nonRoot set → `run -mask a -mask b -read-only c -stand-ins &lt;dir&gt;`. Correct.
- `ParseRunnerArgs`: no positional argument → error, and `initCommand` exits 2. `-uid 5 -gid 6 dir` → User {5,6}. Correct. A uid sent without a gid would give gid 0xFFFFFFFF, but the server always writes both, so the caller is trusted.
- `runnerAttributes(false,false)` (root): NEWNET|NEWPID as clone flags, NEWNS through Unshareflags, no ambient capabilities. Correct.
  - `(true,true)` adds NEWUSER, single-uid maps and ambient SYS_ADMIN and NET_ADMIN. Correct.
- `ensureRunUser`: unknown user → `useradd`, then a second lookup. A `useradd` failure is returned. Correct.
- `PrepareRunNamespace`:
  - A missing mask path is skipped. A Stat error other than not-exist is returned as "mask". Correct.
  - A mount table with no `/` → error. Correct.
  - `/` already `ro` is remounted anyway. Harmless.
- `readOnlyRemounts`:
  - [`/` ext4, `/boot/efi` vfat, `/proc` proc, `/proc/sys/fs/binfmt_misc` autofs, `/run` tmpfs (mask), `/run/user/1000` tmpfs, `/srv/lf` tmpfs] → only `/boot/efi`. Correct.
  - Entries listed before the last `/` count as covered (`atOrBelow(x,"/")` holds). Correct.
  - An injected tmpfs path is kept. An injected path already `ro` is skipped. Correct.
- `remountFlags`: `rw,nosuid,nodev,relatime` → REMOUNT|BIND|RDONLY|NOSUID|NODEV|RELATIME. With no atime option → STRICTATIME. Correct, except finding 3.
- `unescapeMountField`:
  - `a\040b` → `a b`. Correct.
  - A trailing `\04` (too short) is copied raw. Correct.
  - `\777` overflows 8 bits and is copied raw. Correct.
- `parseMountTable`: a line with fewer than 4 fields is skipped. Correct.
- `bringLoopbackUp`: socket, GET flags, OR IFF_UP, SET. Errors are named. Correct.
- `RunInit`:
  - A failing stand-in bind returns before any command. Correct.
  - fd 3: `closeOnExec` in init, then `ExtraFiles[0]` is fd 3 itself. Go clears CLOEXEC when fd[i]==i, so the child holds it. Correct.
  - `Credential` with `Groups: []uint32{}` → setgroups(0). Correct.
  - Exec of `/proc/self/exe` as the run user: the magic link skips path-walk permission, but the inode's execute bit is still checked. See finding 1.
- `reapUntil`: an orphan reaped first → loop continues. Commands killed by a signal → error, and init exits 1. EINTR retried. Correct.
- `startRunner`:
  - nested start fails with EPERM → warn, then retry in the shared namespace. Correct.
  - nested start fails with ENOENT (binary missing) → the same "user namespace refused" warning and a second doomed start. See finding 4.
- `runCommands` / `endRunner`:
  - ctx cancelled while running → SIGKILL init → wait. The result pipe reaches EOF because every holder is in the namespace. Correct.
  - Kill after a natural exit → ErrProcessDone is logged, then the wait. Correct.
  - Overdue → same path. Correct.
- `runSession.run` with a user: own() fails → logged, no runner started, directory removed and released. Correct.
- `connection.startRun`: `c.dialer.root.owner` cannot dereference a nil root, since a grant needs `root.newRun`. Correct.
- `prepareRAMRoot`:
  - NonRoot → sweep, then return without `prepareInstallDirs`. Correct.
  - Root mode with `ensureRunUser` failing → returns nil and leaves the tmpfs mounted. The warning names the wrong way forward (finding 5).
  - Mount failing → `prepareInstallDirs` is skipped (finding 5).
- `ownSharedDirs`: a fresh root is correct. A root kept from an earlier server is not (finding 2).
- `runDir.own`: a symlink in the tree gets Lchown and is not followed. Correct.
- `prepareInstallDirs`: Chmod 0700, then MkdirAll with Chmod 0755. Correct.
- `cmd/lymfarm` `serveCommand`: without `-test-root`, opts.Steps = DefaultMountSteps. The RAM root `/srv/lf` lies under no mask. Correct.

**Findings**

1. MEDIUM, design. `internal/farmserve/namespace_linux.go:647` (`RunInit` exec of `selfExecutable` as `opts.User`).
   In production the commands process execs the server binary through `/proc/self/exe` after dropping to the run user. Nothing makes that binary executable by others, so a 0700 root-owned binary fails every run's commands at start.
   - The magic link bypasses the root-only install directory's search permission, but not the file's own execute bit.
   - The repository keeps farm binaries at 0700: `internal/gatecli/pair.go:283`, `partial.Chmod(0o700)` in `keepFarmServer`.
   - `prepareInstallDirs` (`internal/farmserve/serve.go:187-194`) sets no mode on the binary.
   - The root path is untested, so no test would catch it.

2. MEDIUM, design. `internal/farmserve/ramroot.go:70-77` (`ownSharedDirs`).
   Only the top-level `prebuilt`, `gocache` and `gomodcache` directories are chowned. Their contents are not, yet `sweep` keeps them and `mountTmpfs` reuses an already-mounted tmpfs (`ramroot_linux.go:26-29`). After a server restart or update over a root kept from an earlier server, whose runs ran as root, the cache subdirectories and module trees stay root-owned. The run user then cannot write the module cache or the cache's entries.

3. LOW, design. `internal/farmserve/namespace_linux.go:588-606` (`remountFlags`).
   The kept-flag set omits `nosymfollow`. The bind remount therefore clears `nosymfollow` on any mount that had it, loosening the mount while it is made read-only. The decision asks to keep each mount's other flags.

4. LOW, design. `internal/farmserve/runsession.go:188-194` (`startRunner`).
   The fallback fires on any start error of the nested attempt, such as a missing runner binary or a pipe failure, not only a refused user namespace. Such a failure is misreported as "a runner's own user namespace was refused", and the start is retried in the shared namespace.

5. LOW, design. `internal/farmserve/serve.go:160-181` (`prepareRAMRoot`).
   - When `ensureRunUser` fails on a server already running as root, the warning's way forward ("start the farm from its shortcut, which runs the server as root") is wrong. The cause is `useradd` or the lookup, not missing root. The swept tmpfs also stays mounted.
   - When the mount or the run user fails, `prepareInstallDirs` never runs. The install directory then keeps its old mode, though D11 makes it root-only regardless of the RAM root.

Tool calls:
- Grep of `FarmRAMRootDir` and of install-mode chmods in gatecli and farmwire: to check whether the RAM root sits under a mask, and the installed binary's mode. My context had neither.
- Read of `internal/gatecli/pair.go:440-485` and a grep of `FarmStartScriptPrefix` usage: to see how the start script and binary are installed and with what mode.
- Read of `internal/gatecli/pair.go:262-290` (`keepFarmServer`) and a grep of `FarmBinaryName`: to trace the kept binary's mode, which the manifest lacked.
