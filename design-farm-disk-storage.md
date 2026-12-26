# Let the farm keep a hub's files on disk, by default

`farm-disk-storage` · Task · feature, farm, gate · running · Code-Burler-Review

Decided by the operator on 2026-12-26.

## Why

The farm keeps everything a run uses in a RAM root: caches, trees, builds and temporary files.
That was made so that work code sent from a laptop would never lie on a private machine's disk.
The operator has found that no rule asks for that, and wants the space instead.

On Septim the RAM root is 16 GB of WSL's 32 GB.
On 2026-12-26 three whole `tier2` gates at once passed there.
Four with one more run beside them, and six, filled the root, and their runs lost their verdict to `no space left on device`.
The caches share a bound of 8 GB, and new runs wait while they are over it, which a C# hub meets soon.
The caches are also lost each time the farm is turned off.

## What the operator decided

- **Per hub:** a setting says whether the hub's files on the farm lie on `disk` or in `ram`. `disk` is the default; `ram` is for the rare hub that needs it.
- **Clean-up:** nothing stays on disk longer than one day after its last use. The first use of the farm in a day may build anew.
- The place on Septim is the disk of the Ubuntu distribution as it is, with no virtual disk of its own.

## The work

1. A hub setting in the gate config, such as `gate.farm.storage: disk|ram`, sent with each request.
   Under `disk` the caches, the tree stores, the kept builds, the run directories and their temporary files all lie on disk.
2. Two separate roots on the farm, each with its own directories per peer.
   Hubs of one machine share caches today, so a hub on `ram` must share nothing with one on `disk`:
   no file of a `ram` hub, compiled code included, may reach the disk root, and a test holds that.
   What is shared across hubs and holds no hub's code, such as toolchains, may stay where it is.
3. The farm machine's own say, in the `lym peer` settings: whether it allows disk at all, and the bound.
   The operator wants 200 GB on Septim, so 200 GB is the default, or half of the disk's free space where that is less.
   A `disk` hub on a machine that allows none runs in RAM there. A hub on `ram` never runs on disk.
4. The clean-up of the disk root, on top of today's trim by least recent use:
   - an item unused for 24 hours goes, at the server's start and while it runs, never one a run holds;
   - what a peer that is no longer linked left there goes, and what a hub left there that changed to `ram`;
   - what the runs of an earlier server left goes at the start, as the sweep of the RAM root does today;
   - when the disk runs low, the trim goes further and new runs wait, as for the RAM root;
   - one verb on the farm machine empties the disk root.
5. A last use must be a real one. The doc of `lymnet/farmserve` says that Go modules and NuGet packages count as used when they were extracted.
   With a limit of one day a package in daily use would then go each day, so mark it when a grant names it.
6. The RAM root's size: where disk is allowed it no longer needs 16 GB of the machine's memory at all times, so give the space back until a `ram` hub runs.
7. `lym gate status` shows both roots with their size, free space and bound.
8. An older farm or an older hub on the other side keeps today's RAM root, and says so.

## Watch out for

- In WSL the free space inside Ubuntu is that of its virtual disk, not of the Windows disk under it.
  The virtual disk grows and does not shrink by itself, so the bound is the guard that counts, and it must cover run files as well as caches.
- Listing every item before each grant is cheap at 8 GB and may not be at 200 GB: a grant must not wait for a walk of the whole cache.
- Runs that hold a file open, links between a run's directory and the shared caches, and copies that relied on one file system.

Update `docs/gate-farm.md` and the setup scripts with it.
The measurement of disk against RAM is the entry `farm-disk-measure`.
