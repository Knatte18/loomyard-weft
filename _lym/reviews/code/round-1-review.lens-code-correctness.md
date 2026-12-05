```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function, branch and error path the diff adds or changes on concrete inputs.

**Per function or branch: the case I ran, correct or not**
- `probeNotRoot`: euid 0 refuses and names `lymfarm`; euid 1000 returns nil. Correct.
  - `StartFarm` maps the test's own uid, not 0, so test servers still pass the probe.
- `resolveSSHTarget`: correct for each user form.
  - `ssh://root@h:1` resolves to user `root` and is refused.
  - An empty user resolves to the local login and is refused unless that login is `lymfarm`.
  - `lymfarm@h` is accepted.
- `runFarmPair` order: `farmSetupPackages` and `resolveSSHTarget` both run before the token or script is written. Correct.
- `farmSetupPackages`: correct for each input.
  - Empty `Packages` gives `[git tmux]`.
  - Duplicates are dropped.
  - `"gcc; rm -rf /"`, `""` and `"Jq"` are refused with nil packages.
  - A dotnet toolchain adds `libunwind8 libicu-dev` once.
- `serverFileMasks`: correct for each input.
  - `("", "")` gives none.
  - `("install", "")` gives the install directory alone.
  - Production gets `/var/lib/lymfarm`, `/srv/lf/trees` and `/srv/lf/builds`, because `RAMRoot` is set in `serveOptions` before `Run` appends the masks.
- `PrepareRunNamespace` with a store mask on a fresh root: the probe runs before `prepareRAMRoot`, the path does not exist, and the mask is skipped. Correct.
- `RunInit` with the install directory masked: the commands process starts through `/proc/self/exe`. Correct.
- `clearAmbientCapabilities`: the thread is locked, and `cmd.Start` forks from that same goroutine's thread, so ambient is 0 and CapEff is 0. The inheritable set is not cleared (finding 5).
- `startInNamespaces`:
  - Nested start succeeds: correct.
  - A production farm user whose kernel refuses user namespaces: the fallback retries with `AmbientCaps` the user cannot raise. The second error replaces the first (finding 6).
- `runnerAttributes(false)` with a non-root server: fails with EPERM, as its doc states. Correct.
- `mountTmpfs`: a tmpfs already mounted is kept; none mounted and no capability returns EPERM, and the server serves without a root. Correct.
- `prepareRAMRoot` / `makeStores` on a tmpfs left by the old root-mode server: `MkdirAll` succeeds on the existing root-owned 0700 `trees`, so the error path is never taken (finding 1).
- `provision`:
  - Nothing lacking returns "".
  - A lacking package with tools at the floor logs it and returns "".
  - `git 2.40.1` returns the floor refusal.
  - A held update with the context ending returns the restarting refusal.
  - Correct.
- `toolBelowFloor`: an unparsable line is admitted; a parsed failure refuses. Correct.
- `finishProvision` / `ProvisionState` without `Installed`: the hub decodes with plain `json.Unmarshal`, so an older farm that still sends `installed` is tolerated. Correct.
- `receiveDependencies` / `makeCacheDirs` / `installFile` without an owner:
  - EEXIST is now folded into the `Mkdir` check.
  - A component that is a file still errors through the `Lstat` branch.
  - Correct.
- `LimitCoreDumps(true)` in the server, with production runners passing `false`: a hard limit of unlimited sets 1/1, which is correct. A hard limit of 0 makes every runner fail (finding 4).
- Setup script step 4 (users, directories, fstab, mount): the remount check can never fire (finding 1), and `pkill -x lymfarm` can miss the old server (finding 2).
- Setup script step 3 (packages): `dpkg -s` accepts a package that dpkg lists only with its config files left (finding 3).
- Setup script step 5 (sshd and keys): correct for a fresh and for a root-paired machine.
  - The `sed` removes only lines ending in ` lymfarm`.
  - The `grep -qF || echo` pair is safe under `set -e`.
  - The new `rem`/`sh -c` lines carry no `%`, and every `|`, `&gt;&gt;` and `;` sits inside double quotes, which batch does not interpret.

**Findings**

1. **BLOCKING, design** — `internal/gatecli/farmssh.go:225`, setup step 4: when a root-paired farm is moved, the remount branch can never run.
   - `install -d -o {user} … {install} {ramroot}` runs before the check, and it chowns an existing directory or mountpoint to the farm user.
   - So `find {ramroot} -maxdepth 0 -user {user} | grep -q .` always succeeds, and `umount &amp;&amp; mount` never runs.
   - The old root-mode server mounted its tmpfs in the distribution's own mount namespace, without `uid=`. That tmpfs survives the `pkill`.
   - Its `trees` and `builds` stay root-owned 0700, and `gocache` and `prebuilt` stay owned by `lymfarm-run`. `ramroot.go:95` keeps them in the sweep, and `makeStores`' `MkdirAll` succeeds on them.
   - The farm user's server then cannot write the Go cache or open the tree store until WSL restarts. The migration steps in `docs/gate-farm.md` never ask for a restart.
   - Fix: run the ownership check before `install -d` touches `{ramroot}`, or remount whenever the mount lacks the fstab's `uid=`.

2. **MEDIUM, design** — `internal/gatecli/farmssh.go:225`: `pkill -u root -x lymfarm` misses a root server that runs from another file name.
   - The start script can run `lymfarm.previous` (`pair.go:605`, `lymdirs.FarmPreviousServerName`). Its comm is `lymfarm.previou`, which the exact match on `lymfarm` misses.
   - `pkill -x` also misses a server running from a fetch temp name.
   - That root server keeps its flock in `/var/lib/lymfarm`. The farm user's start hands its pairing to the old server, whose socket the `chown -R` has just given to the farm user, so the farm keeps running as root.
   - Fix: kill the pid in `/var/lib/lymfarm/lymfarm.pid`, or match on the executable path under the install directory.

3. **LOW, design** — `internal/gatecli/farmssh.go:220`, setup step 3: `dpkg -s {packages}` exits 0 for a package left in the config-files state, so the script skips the install.
   - `readInstalledPackages` counts such a package as missing, so the farm logs it as lacking on every provision, and rerunning the script never fixes it.
   - Fix: check `dpkg-query -W -f='${db:Status-Status}'` for `installed`.

4. **LOW, design** — `cmd/lymfarm/main.go:57` together with `internal/farmserve/namespace_linux.go:180`: a server started under a hard core limit below 1 still starts, but every production runner fails.
   - The server keeps the lower hard limit, as `LimitCoreDumps(true)` allows.
   - Production runners call `LimitCoreDumps(false)` in a nested user namespace, where raising the hard limit is refused. So every runner, the namespace probe's included, ends.
   - The probe's way forward, `wsl --update`, does not name the real cause. The comments at `cmd/lymfarm/main.go:12-13` and `internal/gaterun/child_unix.go:26-28` present that limit as supported.
   - Fix: refuse to start under a hard limit below 1 with its own cause, or let production runners keep the lower limit too.

5. **LOW, design** — `internal/farmserve/sandbox_linux.go:557-563`: `clearAmbientCapabilities` clears the ambient set but leaves the inheritable set raised.
   - Go raised CAP_SYS_ADMIN and CAP_NET_ADMIN into the inheritable set when it set them ambient for the runner, and the inheritable set survives exec.
   - The commands process therefore keeps CapInh nonzero, and the runner's permitted set holds both capabilities.
   - Under no_new_privs, a command that execs a host file whose inheritable file capabilities include CAP_SYS_ADMIN gets it back, since the clamp keeps it inside the runner's permitted set. With it, the command could unmount a mask.
   - `TestRunnerNamespacesAndMounts` asserts only CapEff and CapAmb.
   - Fix: also clear the inheritable set, or drop both capabilities from the bounding set, before the commands start.

6. **LOW, design** — `internal/farmserve/launch.go:153-160` (`startInNamespaces`): the real cause is lost when the kernel refuses the nested user namespace.
   - The fallback `start(false)` still asks for `AmbientCaps`, which a farm user without capabilities cannot raise, so it always fails with EPERM.
   - That EPERM is what the probe and the run return; the refusal itself survives only in a log warning.
   - The farm's start log then names EPERM rather than the refused user namespace that `docs/gate-farm.md` describes.
   - Fix: in production, return the nested start's error, or join both errors.

No throwaway repositories created.

Tool calls:
1. Grepped `runner*.go` for mount and capability calls, and `RunInit`'s callers, to check whether the commands process needs any capability. The manifest held no runner or commands-mode code.
2. Read `Run`'s defaulting in `serve.go:150-195` and grepped `cmd/lymfarm/main.go` for `RAMRoot`/`InstallDir`, to check that the masks get the production paths. The manifest showed `serveHeld`, not `Run`'s opening.
3. Grepped the test servers' `-test-root` uses and read `lymbin.InstallFarm`, to check whether a test root could lie inside the masked install directory. The manifest lacked both.
