# The caller brings the farm server up to its own build

A rebuilt `lym` now updates the farm server with no copy by hand, and a build that fails its probe never replaces a working server.

## What changes

**Caller side (`internal/farmlisten`, `internal/gatecli`).**
At each farm connection the listener reads the SHA-256 of the `lymfarm` installed beside `lym` (`Options.FarmBinary`, set from `selfexec.FarmBinary`).
When the farm's Hello names another build id, the listener sends an `UpdateRequest` naming its build, then streams the binary in `UpdateChunk` frames instead of a Provision.
Until the farm restarts as that build and connects again, the farm is down for the hub, and the state record names the cause.
When the farm refuses the update, its cause becomes the down reason.
A `lymfarm` beside `lym` that cannot be read keeps the farm down with that cause.
`DownReason` and the lease path now report a farm's down cause before a protocol mismatch, because an update is how a farm of another protocol is brought level.

**Server side (`internal/farmserve`, `cmd/lymfarm`).**
- Once a caller of another build asks for an update, the server grants that caller no run.
- While it takes the update, the scheduler holds every new grant of every caller and names the update as the queue report's hold.
  Runs already granted go on.
- The binary is received into `.update-*` in the install directory and must match the SHA-256 it was asked for.
- Once no run holds slots and no provision is running, the server runs the binary's `--probe` with its own serve flags.
- A probe that passes on the server's handshake version keeps the server's own binary as `lymfarm.previous` and puts the new one in place.
  The process then `exec`s the new binary as `serve -swapped`, keeping its pid, namespaces and RAM root.
- A `-swapped` start reads no pairing and serves the stored ones.
  It removes `lymfarm.previous` after its first connection.
  If its start probes fail, it puts the previous binary back and restarts as that.
- A failed probe, or a swapped start that failed, is recorded as refused in `update.json` in the install directory.
  The caller is told the cause through a down `ProvisionState`.
- A farm takes at most one update per 10 minutes (`DefaultUpdateEvery`).
  A caller of another build that asks within that window reads as down, and its connection is closed when the window ends, so its next connection asks again.

**Frozen parts (`internal/farmwire`).**
The update's frames and their order, and `SwappedFlag`, are documented as frozen with the handshake, because one build hands them to another.
`internal/lymdirs` names the update file prefix and the update record.

## Design decisions

- The farm tells a caller of another build that it is down through the existing `ProvisionState` message.
  This changes no message shape, so `ProtocolVersion` stays at 4.
- The binary is written to the install directory as it arrives, not only once the farm is idle.
  It is put in place only after the probe passes.
- A refusal lasts until the caller asks for another build.
  A start of the server, or a pairing handed to a running one, also clears it.
  That makes "fix the machine, then start the farm again from its shortcut" a working way forward for a build whose start probes failed on the machine.
- A second update requested while one is pending is refused.
  That caller's connection is closed when the pending update ends, so it asks again.
- A lease request held for the update is lost when the process restarts, so the caller's lease fails and the tier runs locally.
- No provision starts while the binary is put in place, and the swap waits for provisions already running, so no package install is cut short.
- `-test-fail-start <sha256>` is a test-only serve flag.
  It fails the start probes of the build it names, which lets a test drive a swapped start into its fallback.
- The tests build a second binary by appending bytes to the built `lymfarm`.
  It differs from the first only in content, as a dirty-tree build differs only in its recorded build state, so the update path depends on the SHA-256 alone.

## Tests

- `internal/farmserve`, `TestUpdate` (tier1, built server against real listeners):
  - an update from a second hub's caller waits for the first hub's active run;
  - the first hub's next lease request stays unanswered under the update hold;
  - the server swaps, restarts in place, removes `lymfarm.previous` and serves the updated caller's run;
  - the first hub reads as down within the 10-minute bound;
  - a binary whose probe exits 5 leaves the old server serving, and the farm reads as down with the cause;
  - a swapped start whose start probes fail restores the previous binary, which serves a caller of its own build.
- `internal/farmserve`, tier0:
  - `TestUpdateRefusal` covers the refused build, the window and an open farm;
  - `TestACallerOfAnotherBuildIsGrantedNoRun` covers the lease refusal and the down notice;
  - a `TestScheduler` row holds grants during an update and grants them once it ends.
- `internal/farmlisten`, tier0:
  - `TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers` checks a multi-chunk binary reassembled by offset, the Provision sent to a farm of the same build, and an unreadable binary;
  - a `TestDownReason` row puts the down cause before a protocol mismatch.

## Merge danger

**Door:** one-way
**Blast radius:** farm

Once a farm runs this build, later `lymfarm` builds read its `-swapped` flag and its `update.json`.
A farm updated by a caller keeps the new binary after a revert.
If this is wrong, a farm may refuse every run of a hub until it is started again from its shortcut.
