## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity LOW, open in rounds 2)
  - disk-root-outlives-farm-role (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7f2aec -->
- Ruled by arbiter on 2026-12-26, on finding F9, at round 1 at Code-Bouncer of run farm-disk-storage: Build it for a machine that drops its farm role while its peer service runs, and accept the gap for \`lym peer leave\`. Build: once the policy covers no peer and no run holds slots on disk, the server removes every peer's files from the disk root within a minute or so, not at the next hourly clean-up; its status record says whether the disk root still holds any peer's files, written anew when that changes; and decideServerStep takes stepStop only when it holds none. A record of an earlier build, which lacks the field, reads as holding none, so such a server is stopped as today. Do not empty the root inside the stop, whose wait is one minute. Add rows to the serverkeeper test for both cases and a test that the server removes the files without waiting for the hourly clean-up. Accepted gap: \`lym peer leave\` still ends the own-user server at once and does not wait for the removal. docs/gate-farm.md, under Disk or RAM, and the note in the verb's answer say that files on disk may then stay, and name the step: before leaving, run \`lym peer join --farm-for none\` and wait until the farm server has stopped.
<!-- /lym:ruling arbiter-r1-7f2aec -->

<!-- lym:ruling arbiter-r1-01ee2e -->
- Ruled by arbiter on 2026-12-26, on finding F15, at round 1 at Code-Bouncer of run farm-disk-storage: No change to the setup scripts. The entry's "and the setup scripts with it" reaches what the disk root makes wrong or missing there, and that is nothing: the disk root lies below the install directory the Windows script already makes, the server makes the root itself, the RAM root keeps its size for a hub on \`ram\` and takes memory only for its files, and no comment in the script is made false. A comment-only edit would raise WindowsSetupRevision and have the operator run the script again on every WSL farm machine for no effect.
<!-- /lym:ruling arbiter-r1-01ee2e -->

<!-- lym:ruling arbiter-r2-c21914 -->
- Ruled by arbiter on 2026-12-26, on finding F2, at round 2 at Code-Bouncer of run farm-disk-storage: No change to the setup scripts, as ruled on F15 of round 1: the disk root lies below the install directory the Windows script already makes, the server makes the root itself, and no statement in the script is made false, while a comment-only edit would raise WindowsSetupRevision and have the operator run the script again on every WSL farm machine for no effect.
<!-- /lym:ruling arbiter-r2-c21914 -->
