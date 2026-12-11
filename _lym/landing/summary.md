# Report the Node distribution send to a farm that lacks the version

The earlier study `docs/research/ts-farm-node-toolchain.md` ran the TypeScript sandbox hub's vitest tier on the farm,
but the farm already held Node `v22.24.0`, so the listener never sent a Node distribution.
This change adds `docs/research/ts-farm-node-dist-send.md`, which records a run of that send.

A gate call from Neve put an unpacked `node-v22.23.5` release from nodejs.org first on `PATH`.
Septim's hello listed one `typescript` toolchain, `v22.24.0`, so the listener logged
`farmlisten: sending a farm this machine's toolchain distribution ... version=v22.23.5`
and the farm was provisioned 1.7 s later.
The vitest tier then passed on `farm:septim`, 9 of 9, on the first run.
No code change was needed.

Other edits:

- `docs/research/ts-farm-node-toolchain.md` moves to `status: acted-on`, its outcome naming this follow-up.
- `docs/research/README.md` lists the new study, with an `open` outcome, under the earlier one.

## Design decisions

- The call ran from the TypeScript sandbox hub's prime, not from this repository,
  since the vitest tier is configured only in the sandbox hub.
  The distribution was unpacked in a scratch directory and removed afterwards; nothing was taken out of the farm's toolchain store,
  which now holds `v22.23.5` beside `v22.24.0`.
- No listener was running in the sandbox hub before the call, so the call started one that inherited the call's `PATH`.
  The report states that a listener already running with `v22.24.0` provisioned would have sent nothing,
  and that a run asking for another version stays on the caller's machine, as `internal/farmlisten/doc.go` says.
  That case was read, not run.
- The report states that the run used `v22.23.5` on the farm by inference from `internal/farmlisten/doc.go`
  (each relayed run asks for the provisioned toolchain), since the tier's output prints no Node version.

## To check by hand

- In `docs/research/ts-farm-node-dist-send.md`, section "What the setup depends on":
  confirm the line that the listener reads its toolchain from its `PATH` as it starts and again at most once a minute,
  draining when the read differs, matches the `draining` closure and `anchorToolchainRecheck` in `internal/gatecli/farm.go`
  and `farmcore.DrainToolchainMoved` in `listenerDrainCause`.
- In the same report's "Left behind" section, the drain cause and the 15:37:39 time come from the sandbox hub's listener state record
  (`drain_cause`, `provisioned`, `lost.at`), which the report does not quote; 15:37:39 is when the listener lost the farm.
- `docs/gate-farm.md` and `docs/python-hub.md` still say a listener reads the toolchain once;
  this change leaves them as they are, though the once-a-minute recheck contradicts that wording.

## Merge danger

**Door:** two-way
**Blast radius:** docs
