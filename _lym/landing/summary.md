# Size the farm RAM root from the farm machine's memory

The farm's RAM root at `/srv/lf` was a fixed 16 GB tmpfs.
A farm machine with far more memory than that held new runs whenever the root's free space dropped under its 4096 MB floor, even with slots free, so memory and not slots capped the farm.

## What changes

- **Sizing rule** (`lymnet/peerengine/ramroot.go`).
  The root's size is the machine's memory (`MemTotal` from `/proc/meminfo`) less 2 GB per run slot for the slots' test processes and 4 GB for the machine's own processes.
  It is never under 16 GB.
  The slots are the sum of the approved peers' caps, or two per 16 hardware threads while no peer is approved.
  `DefaultSlots` moved here from `farmserve` so the sizing and the approval's slot capacity share one rule.
- **Per-machine override.**
  The peer record holds `ram_root_mb`, a size the operator sets in place of the rule.
  The new verb `lym peer ram-root` shows the size with the memory, slots and set size it follows.
  `lym peer ram-root <MB>` sets a size of 16384 MB or more, and `lym peer ram-root auto` drops it.
- **Own-user farm server.**
  It mounts its RAM root at the size the record and memory call for, in place of the fixed constant.
  Before each weighing of a grant it reads that size again and remounts its tmpfs (`MS_REMOUNT`) when the size changed, whether the setting, the slots or the memory changed it.
  A size the tmpfs cannot take, such as one below what its files hold, is logged once per size, and the root keeps its size.
- **Farm-user machine in WSL.**
  The server there cannot remount a root that fstab mounted, so the Windows script does it:
  - step 3 computes the size from WSL's memory as it runs, rewrites the `/etc/fstab` line and remounts a root that is already mounted;
  - step 9 records the mounted size in `windows-setup.json`;
  - `LackingRootSteps` names the Windows script as lacking while that recorded size differs from what the machine calls for now.

  `WindowsSetupRevision` rises to 2.
- **`.wslconfig` memory.**
  Step 1 of the Windows script sets `memory` to the farm's need: the least root, or the set size, plus the slots' and the distribution's memory.
  It sets it only where the key is missing or smaller.
  The script's comment names that need, the root size and the slot count.
- **Status.**
  `QueueReport` carries `ram_root_mb` and `ram_root_free_mb`, and `lym gate status` shows them as `ram_root`.
  The low-free-space hold and the busy refusal now name the root's size beside its free space.
- `netdirs.FarmRAMRootSize` and its `lymdirs` alias are gone.
  A server that mounts its own root outside own-user mode, as a test server does, still mounts the least size.

## Design decisions

- **Per-slot memory.**
  The 2 GB per slot and the 4 GB reserve are constants in `peerengine`, not config.
  The farm machine reads no hub's `gate.memory_quit_mb`, and the sizes are what a slot's test processes take in practice.
- **Remount trigger.**
  The own-user server checks the size at grant weighing, the moment free space matters.
  That spares it a timer, and it reads the record and `/proc/meminfo` only then.
- **Farm-user mounts.**
  Remounting there needs root, so lym names the Windows script as lacking rather than remounting the root itself.
  The script computes the size in its own shell after it may have restarted WSL with new memory, so the size it records matches the memory WSL has afterwards.
- **New wire fields.**
  The queue report's new fields are `omitempty`, so a farm of an earlier build reports none and the status leaves `ram_root` out.

## Check by hand

- The Windows script's new PowerShell (the `memory` match and replace) and its shell (the size arithmetic, the `sed` of the fstab line, the remount and the `df` read for the record) were checked by text assertions only.
  Run it once on a WSL farm machine: check that `.wslconfig` gets `memory=<N>GB` and that `findmnt /srv/lf` shows the computed size.
  Then check that `lym peer start` names no Windows script afterwards.
- The own-user live remount runs in the server's user namespace, and no automated test drives it.
  Start an own-user farm and run `lym peer ram-root <MB>`.
  Then check that the farm log line `mounted the RAM root again at a new size` appears at the next grant and that `lym gate status` shows the new `ram_root.size_mb`.
- `lym peer ram-root` has no CLI test of its own; the sizing and the record write it calls are tested in `peerengine`.

## Merge danger

**Door:** two-way
**Blast radius:** farm
