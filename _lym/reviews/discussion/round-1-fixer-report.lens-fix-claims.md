```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked the fix's new factual claims against the code at HEAD.

**BLOCKING.** D3's `lym area stop` bullet now says: "ends the processes the hub's `runproc` records under the host lym temp root name, which no area process writes".
- **Summary:** That location is wrong. The `runproc` records live inside the hub, which the area can write. So an agent can write a record that makes `lym area stop` signal any host pid. This undoes the safeguard in the sentence just before it: "signalling only a pid whose cgroup is a scope of the area, whatever the run records name".
- **Evidence:**
  - `internal/fabriclayout/hubpaths.go:141-142`: `RunProcDir(hub)` returns `filepath.Join(HubScratchDir(hub), lymdirs.RunProcDirName)`, a directory under the hub.
  - D6: "the hub root … Every right but `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`", so area processes can write the hub.
  - The same false premise sits in D3's start-refusal bullet, "a live process in the hub's `runproc` records". There it only reads the records under D3's symlink rule, so it is less harmful, but an agent can still forge or delete a record to steer the check.

**LOW.** The new Constraint says that with `legacy_tiocsti` at 0, "`TIOCSTI` on a terminal that is not the caller's controlling one fails".
- **Summary:** The stated effect is wrong. A caller without `CAP_SYS_ADMIN` was already refused `TIOCSTI` on a terminal that is not its controlling one. `legacy_tiocsti=0` goes further and refuses `TIOCSTI` on every terminal, the caller's own included.
- **Evidence:** Kernel `tty_ioctl` `TIOCSTI` handling (`current->signal->tty != tty && !capable(CAP_SYS_ADMIN)` refuses, independent of the sysctl). This is from memory of the kernel source; I did not read it here.

**Claims that hold:**
- `daemon.lock` exists: `internal/hubgeom/creelgeom.go:31`. It sits in the hub's creel state directory, under the hub.
- `installBinary` replaces the binary by rename.
- `gaterun.RunTiedChild` uses `proc.RunScopedVia` (`internal/gaterun/child.go:93`).
- With a limit of 0, `RunScopedVia` keeps the caller's own cgroup limits (`ownMemoryLimits`).
- The scrub's prefixes come only from registered engines (`internal/shuttleengines/shuttleengines.go:19-28`), so the `GIT_CONFIG_*` entries added after it survive.
- The host server socket comes from `-L <name>` (`internal/reedengine/attach.go:25`).

Tool calls:
1. Grep for `daemon.lock`, the `runproc` directory, the scrub prefixes, the `RunScopedVia` callers and tmux `-L`: these code facts behind the new claims were not in my context.
2. Grep for the creel lock name, the runproc directory function and the scrub prefix source: the first grep did not find them.
3. Read `RunProcDir` and `creelgeom.go`: needed to confirm where the `runproc` records and the creel lock live.
