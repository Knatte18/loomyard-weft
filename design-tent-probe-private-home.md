# Every tented start is refused: the write probe counts the private home as the host

`tent-probe-private-home` · Task · bug, shuttle · running · Code-Burler-Review

With `shuttle.tenting` on, `lym` built from `ef2ddaa2b` and the approved, shipped agent policy, every tented start is refused: `the tenter policy lets a start write ~/.local/state/lym/git-shim ... the approved policy is older than the shipped agent policy`. Seen on `cs` (drift capture) and `sbone` (darn writer) on 2026-12-18; `lyt` has tenting on with the same policy, so it is expected there, not run.

Cause: the policy grants `git-shim/<hash>` inside the private home, a writable tmpfs, so the parent exists in the tent. `probeScript` in `internal/tenting/writeprobe.go` prints the identity `-` for an existing directory, so `writableOf` counts the write without comparing it with the host directory. A start by hand showed the tent directory with another device and inode, and nothing written on the host. `~/.local/state/lym` itself is also guarded and writable inside the tent the same way, so a fix must cover every existing guarded directory and what the walk beneath it finds.

The refusal text and its way forward are wrong for this case too.