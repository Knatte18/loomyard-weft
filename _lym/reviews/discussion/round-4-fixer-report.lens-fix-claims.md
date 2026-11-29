```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims this fix added or rewrote hold (fix-claims lens).

Findings:

- **MEDIUM**: D11, the skip rule "since `/proc/mounts` lists mounts in the order they were made".
  The rule depends on this ordering fact, but nothing in the record pins it, and it is not quite accurate.
  A namespace the runner gets by `CLONE_NEWNS` is a copy of the server's mount tree. The kernel's copy walks that tree parent first, so the entries come out in tree order, not in the order the mounts were made. A `mount --move` on the host changes the order as well.
  The skip still works when a covering mount sits later in tree order, which holds for a mount made later on the same parent. Still, the reason the record gives is not the mechanism, and no evidence line backs it.
  Evidence: the record has no source for the order. I could not read the kernel's `fs/namespace.c` `copy_tree` from here, so the tree-order point comes from memory.
  A safer basis is `/proc/self/mountinfo`, which gives each mount's id and its parent's id, so a covered entry can be found without relying on order. Otherwise, mark the order claim as unverified.
- **LOW**: Constraints, the `apt-get` stand-in sentence "compares the exit code … with the update answer's recording".
  The Open risks entry names who records the install and held-lock answers. Nobody is named for the update answer's own recording, the one taken without a held lock, so it is unclear whether the implementation run records it unprivileged on Neve or the operator records it as root on Septim.
  Evidence: the Open risks bullet lists only the held-lock commands and the install command, and the Constraints sentence says only "the install and held-lock answers need root".

These claims held:
- The `WSLInterop` path: `internal/termwindow/termwindow.go:34` reads `/proc/sys/fs/binfmt_misc/WSLInterop`.
- "A `wsl.conf` lacking it is a missing file, as on Neve": `/etc/wsl.conf` does not exist on Neve.
- "Neve's `/proc/swaps` cut to its header line": Neve lists `/swapfile`, and `pattern/PATTERN-test-stand-ins.md:57` allows a test to cut recordings.
- `SECCOMP_RET_ERRNO` with data 0 returning 0, and the 277-character count for the `PATTERN-gate-farm` text.

Tool calls:
- One bash call that greps `termwindow.go` for the binfmt path, checks Neve's `/etc/wsl.conf`, prints `/proc/swaps` and greps `PATTERN.md` for the stand-ins entry. My context had none of these.
- A grep of `pattern/PATTERN-test-stand-ins.md` for its rule on cutting recordings, which my context lacked.
