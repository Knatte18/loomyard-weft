# The farm runner's network, PID and mount namespaces, masks, read-only mounts and uid drop

`farm-runner-namespaces` · Task · feature, gate · starting · Worktree-Create

Decision record: [Sketch](decision-farm-runner-namespaces.md)

Depends on: [`farm-tier-run`](design-farm-tier-run.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-tier-run's runner start and queue. Of D11 it builds the run user, the runner started as root with CLONE_NEWNET and CLONE_NEWPID clone flags and CLONE_NEWNS through Unshareflags, the fresh /proc, the 256 MB tmpfs masks over /run, /mnt/wsl, /mnt/wslg, /tmp, /var/tmp and /dev/shm from one named list the probes' injected set replaces, the bind remount of / read-only, the /proc/mounts walk remounting every other non-memory, non-kernel mount and every injected path read-only and skipping unreachable entries, loopback up, the drop to the run user's uid and gid with no supplementary groups behind the privilege seam, orphan reaping as init, the root-only install directory, the world-readable Go directory and run directories of mode 0700 owned by the run user. The non-root mode's nested user namespace, its fallback to the server's user namespace (which the implementation run reports to its parent when it is taken) and the bind-mounted stand-in for a second disk mount, as the Constraints give them. Of D12 it builds the end of a run by killing its PID namespace's init and freeing the slot only once the namespace is empty; of D14 the farm ending a cancelled or lost run's runner that way. The seccomp filter, no_new_privs, RLIMIT_CORE and the environment are farm-runner-seccomp-env's.
Delivers: Every farm run in its own network, PID and mount namespaces, loopback only, with masked host sockets and read-only disk mounts, ended whole when cancelled.
Exports: the runner's namespace and mount steps as one function farm-start-probes runs as its start probe.

The part changes these packages:

- internal/farmserve (about 1100 changed lines)
- cmd/lymfarm (about 60 changed lines)
