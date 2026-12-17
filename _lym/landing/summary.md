# Move the gate farm into the lymnet module behind a job interface

The farm server, the caller's listener, the wire protocol and the farm test kit move from `internal/` into `lymnet`,
so that what machines working together need stands apart from the CLI, with the farm as one consumer.
The module imports no lym package.
Commands of `lym farm` and `lym gate farm` are meant to behave as before, and `farmwire.ProtocolVersion` is unchanged.

## Where things went

- Network layer: `farmwire`, `farmlisten` (now with the lease client that was `internal/gateslot/farmlease.go`),
  `sshdest` (the SSH destination parser, taken out of `farmcore`), `netlog`,
  and the farm's names in `netdirs`, which `lymdirs` now re-exports.
- Farm layer: `farmserve`, `farmcaller` (the calling machine's provisioning, split out of the listener),
  `farmlang` and `farmjob`, beside `farmcore`.
- `cmd/lym/farm.go` is wiring that hands lym's facts to `farmserve`; `lym farm watch` is still served by lym.
  The CLI packages and `gateslot`'s hub side stay in lym.
- `internal/farmlive` holds tests alone: the farm tests that need a built `lym`.

## Design decisions

- **The farm runs commands through one interface, `farmjob.Jobs`.**
  `cmd/lym/farmjob.go` implements it on `gaterun.RunAttempt`.
- **The farm learns of languages as plain data.**
  `gateslot.FarmFacts` builds `farmlang.Table` from `langtable.Shipped()`,
  so no code of the module reads the language table or lym's config.
  Kind registries in the module are held to the kind lists `farmlang` exports.
- **A link carries named consumer channels (`farmlisten.Channel`).**
  Provisioning is the first one, and a later consumer adds a channel without changing listener code.
  `farmlisten.Run` refuses duplicate names and clashing frame types.
- **The module's two stand-ins for lym are contract-tested in lym.**
  `farmstart.Jobs` is compared with the real job implementation, and the named language fact sets with `langtable`.
- **Module tests build no `lym`.**
  `lymnet/testkit/farmstart` installs the test binary itself as the farm server.
  It also starts a real `sshd` in an unprivileged namespace container,
  which tests the forced command, the `permitlisten` ports and the refusal of an unnamed key.
- **The module boundary is tested.**
  `cmd/lym/networkmodule_test.go` fails on a lym import and on a network-layer import of the farm layer.
  `PATTERN-network-module` states the rule, and `PATTERN-test-stand-ins` gains the exception for the two stand-ins.
- Other entries of `PATTERN.md` are reworded shorter to keep the file within its size headroom.
- The fabric-vocabulary checks now cover the production code of `lymnet`.

The hub facts reader, the boot id file path and moving creel's machine mail onto peer links are not part of this change.

## Tests that now check less

- The memory-guard, CPU-watchdog, stray-file, process-cap, prebuild and spawn-line checks drove `lym farm run`,
  and now start `lym farm commands` directly (`internal/farmlive/commands_integration_linux_test.go`).
  They no longer check that a guard or a prebuild works inside the runner's namespaces and under its filter.
- The farm tests that moved into `lymnet` run their commands through `farmstart.Jobs` instead of the gate's attempt,
  and the stand-in runs no guard and no prebuild.
- `TestUpdate` checks a refused release by its serial and no longer also by its build id.
- `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` checks, after the repin,
  the listener's state instead of the farm's update record.
- `TestTreePackCarriesACommitsTreeToAStore` no longer checks that the checkout's index file is removed;
  `lymnet/internal/gitstore`'s test covers that for the module's own checkout.
- `TestFarmRunRoute`, `TestEnforcement_TestkitInvariant` and the test-only-code, language-literal and JSON-encoding guards
  admit the new module packages and files.

## To check by hand

- The `sshd` tests skip where `sshd`, `newuidmap` or a subordinate id range is missing.
  Confirm that they ran, and did not skip, on a machine that has all three.
- A tier run on a real farm machine after the move is worth doing before relying on the farm.

## Merge danger

**Door:** two-way
**Blast radius:** farm
