# Size the farm RAM root from the machine memory instead of a fixed 16 GB

`farm-ram-root-from-memory` · Task · enhancement, farm · draft

Depends on: [`test-cut-cli-misc`](design-test-cut-cli-misc.md)

## Why

The farm RAM root is a tmpfs of a fixed size, `FarmRAMRootSize = "16g"` in `lymnet/netdirs/farmnames.go`.
On septim it shares WSL memory with the test processes of twelve slots, and when its free space falls under the 4096 MB floor the farm takes no new run until a trim lifts it.
On 2026-12-19 the farm held new runs with 1507 MB free in the root while its slots were busy, so RAM, not slots, capped the farm.
Septim has 64 GB of physical RAM, far more than its WSL uses.

## Scope

- Size the RAM root from the memory the farm machine has, read at mount time, instead of a fixed constant:
  what is left after the slots need for their test processes, with the current 16 GB as the least.
- Let the operator override the size per machine through a peer or farm setting, read where the mount is made.
- Mount the root again at that size when the setting or the machine memory changes, without the operator running a setup script by hand where lym can do it on its own.
- The Windows setup text in `lymnet/peerengine/windowssetup.go` names the WSL memory it needs for the size and slots it sets up, so a Windows peer gets a `.wslconfig` that fits.

## Done when

- A farm on a machine with more memory mounts a larger root, and the gate status names the root size beside its free space.
