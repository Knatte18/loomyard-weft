# Size the farm RAM root from machine memory instead of a fixed 16 GB

The farm's RAM root at `/srv/lf` was a tmpfs of a fixed 16 GB.
On a machine running many slots its free space fell under the floor and the farm took no new run, however much memory the machine had.

The root now takes the machine's memory less 2 GB per run slot and 4 GB for the machine's own processes,
and never less than 16 GB.
The slots are the sum of the approved peers' caps, or two per 16 hardware threads while no peer is approved.

- `lym peer ram-root` shows the size and what it follows.
  `lym peer ram-root <MB>` sets a size of 16384 MB or more in its place, and `auto` drops it.
- An own-user farm server reads the size before each grant and remounts its root when the size changed.
  A size it cannot take, such as one below what the files hold, is logged and the root keeps its size.
- On a farm-user machine in WSL the Windows script sizes, mounts and records the root.
  `WindowsSetupRevision` rises to 2, so every such machine must run `lym peer start` and then the script again.
  The script is also named as lacking while the mounted root differs from a set size,
  or by more than 256 MB from the calculated one.
- `lym gate status` shows `ram_root` with `size_mb` and `free_mb`,
  and a hold or busy refusal for low free space names the size beside the free space.

## Design decisions

- The Windows script raises `memory` in the host's `.wslconfig` to the host's memory less 8 GB for Windows,
  and never under what the farm needs.
  A larger value stays, and so does one the script cannot read, such as one with a `G` unit.
  The script restarts WSL when it changed the file.
- An own-user machine in WSL gets no Windows script.
  WSL's memory, by default half the host's, bounds its root, and raising `.wslconfig` `memory` grows it.
- `lym peer ram-root <MB>` refuses a size above what the slots and the machine's own processes leave, except 16384 MB.
  On a farm-user machine in WSL the Windows script enforces the bound instead, against WSL's whole memory.
- A farm server that mounts its own root and is not in own-user mode still mounts 16 GB.

## To check by hand

Not run or not covered by a test:

- The Windows script's new PowerShell and shell lines ran on neither Windows nor WSL; only their text is asserted.
- The remount of a live root by an own-user server has no test.
- `lym peer ram-root`, its upper bound included, has no test of the verb.

Worth confirming in the code:

- A WSL farm's root grows past 16 GB: `renderWindowsSetupScript` in `lymnet/peerengine/windowssetup.go`
  takes WSL's memory target from the host's memory, not from the least root alone.
- The Windows script, in the same file, takes the `/proc/meminfo` path from `netdirs.MemInfoFile`.
- Step 1 of that script never lowers WSL's memory, a missing or unreadable `memory` key included.
- A set size is bounded by memory, in `runRAMRoot` in `internal/peercli/ramroot.go`
  and in the Windows script's step that mounts the root.
- The set form of `ram-root`, in `runRAMRoot`, refuses neither in a tent nor under a strand.
  It grants no peer access, and memory bounds its size.
- Merge danger below covers the script's rewrite of `.wslconfig`.

## Merge danger

**Door:** one-way
**Blast radius:** machine

A revert leaves the rewritten `.wslconfig` `memory` line and the `/etc/fstab` entry on the host.
WSL's memory applies to every distribution on that Windows host, not the farm's alone.
