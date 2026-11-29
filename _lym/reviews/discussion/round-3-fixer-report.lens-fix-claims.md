```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked every bound, guarantee, behaviour, count and code fact the fix added or rewrote. Three findings.

1. **MEDIUM.** Changed text: D11, "It then reads its namespace's `/proc/mounts` and remounts read-only … every other mount whose filesystem type is not one of a named list…", together with "A mount step or the filter failing ends the runner before any command".
   - Summary: some mounts sit below a path the runner has already masked, and no remount by path can reach them. The design then fails every run on a host that has such a mount.
   - Evidence: D11 runs the masks first: "It then mounts an empty tmpfs … over … `/run` whole". `/proc/mounts` still lists the mounts below a masked path, but their paths now resolve into the empty tmpfs. On Neve, `findmnt` lists `/run/user/1000/doc fuse.portal`. `fuse.portal` is not a memory or kernel type, so the step must remount it. Its path is gone under the `/run` mask, so the remount fails, and under the new failure rule the runner ends before any command.
   - The fix's exemption, "leaving the RAM root and its own masks writable", covers the masks themselves but not the mounts beneath them.
   - Septim may have similar mounts below `/run`, `/mnt/wslg` or `/tmp`, such as `/run/user/&lt;uid&gt;` and `/tmp/.X11-unix`. That was not checked.

2. **MEDIUM.** Changed text: Constraints, "A held-lock answer needs a recording made as root, which no unprivileged contract test drives; the D21 trial checks it."
   - Summary: the sentence says the D21 trial checks the held-lock recording, but D21's trial list holds no such item.
   - Evidence: D21, not changed by the fix, lists the fresh-distro pairing, the start probes, two concurrent runs, a night idle and a wake from sleep, verdict parity, the disk-change listing and `/mnt/wslg`. None of these is an `apt-get` held-lock recording or check.

3. **MEDIUM.** Changed text: D11, "Every log stays in the RAM root, and none reaches WSL2's disk."
   - Summary: the claim is wider than the design. The installer runs on the disk-backed root and writes its own logs there.
   - Evidence: D8 has the server, as root and outside any run namespace, run `apt-get update` and `apt-get … install` on the distro. apt and dpkg write `/var/log/apt/history.log`, `/var/log/apt/term.log` and `/var/log/dpkg.log` on the root filesystem.
   - Those lines name packages, not tree contents, so nothing leaks. The sentence is still false as written: the guarantee should cover the server's and runner's own logs only.

I checked these claims and found that they hold:
- A wildcard listener answers on every interface. Go listens dual-stack for `0.0.0.0`: `favoriteAddrFamily` in `src/net/ipsock_posix.go:142-144` returns `AF_INET6` for a wildcard listen. So IPv6 LAN candidates are answered too.
- Go's `net.Listen` documentation says a host name gets a listener on at most one of the host's addresses (`src/net/dial.go:954`).
- `getent hosts Neve` prints `127.0.1.1 Neve`.
- `/proc/self/status` carries a `Seccomp` line.
- The socket file modes listed for `/run` on Neve.
- The non-native ABI and `no_new_privs` inheritance.
- The logging lines in gitexec and the memory guard (the fixer's reads of `internal/gitexec/gitexec.go:292` and `internal/gatecli/memoryguard.go:286`).

From general kernel knowledge, not driven here:
- A read-only mount does not block a connect to a socket file (`sb_permission` returns `EROFS` only for regular files, directories and symlinks).
- `io_uring` `IORING_OP_SOCKET` gets past a seccomp filter on `socket()`.

Tool calls:
- One Bash call: read Go's `favoriteAddrFamily` to check the wildcard listen family, and grepped the record for D21 to check the held-lock claim. My context held neither.
