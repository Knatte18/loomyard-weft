# Stop counting writes into tenter's private home as host writes

With the shipped agent policy approved and tenting on, every tented start was refused.
The refusal said the policy lets a start write the git shim root under the per-user state directory.
That directory lies in tenter's private home, a writable tmpfs.
tenter makes it there to hold the read-only grant on the shim directory, and a write there never reaches the host.

The write probe in `internal/tenting/writeprobe.go` printed the identity `-` for a write of an existing guarded path or of anything beneath it.
`writableOf` counts a `-` line without comparing it with the host,
so a directory of the private home counted as the host's directory at the same path.

## What changes

- The probe prints the device and inode of every file it finds writable: the guarded path's target, and each file or directory the walk beneath finds.
  The check counts a write only when that file is the same inside the start as on the host, as it already did for a new entry at a missing path.
  A file whose identity either side cannot read still counts.
- The walk beneath a directory runs even where the directory itself is writable.
  A host directory bound beneath a private directory, such as the account directory's write grant under the state directory, still counts.
- Each batch of the walk tests every entry, not just up to the first writable one, and reads the writable entries' identities with one `stat` run.
  A batch with no writable entry starts no more processes than before.
- The probe script no longer ends with a failing status when the last guarded path is an unwritable missing path or a regular file.
- The refusal of a git write no longer claims the approved policy is older than the shipped one.
  It says the approved policy differs from the shipped one, which grants no such write.
  It keeps the copy-and-approve way forward and adds a report through `lym selfreport create` for the case where the approved policy already is the shipped one.

## Design decisions

- The comparison stays in Go, at the path the probe names, as for missing paths before.
  A bind of one host directory at another existing path would be missed, as it was before; tenter binds each grant at its own path.
- In a refused start the walk now covers every writable entry beneath a writable host directory, at the cost of one `rm` per writable directory entry.
  A start that passes pays nothing more, since its guarded directories are unwritable and were walked in full before too.

## To check by hand

The real-tenter test in `internal/tenting/agentpolicy_hub_linux_test.go` now probes the git shim root and wants it not counted.
It runs only where the kernel enforces Landlock.
Starting a tented session on a hub with tenting on, under the shipped policy, confirms the fix end to end.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
