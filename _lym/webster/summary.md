# Farm core: lymfarm, farmwire, the hub listener, pairing and the gaterun move

All batches in the card list recorded `done`.
What each batch covered is stated here by its card-list intent; the files named are those the scope guard reported.

## 01-lymdirs-farm-paths

Farm paths named in `internal/lymdirs`, the farm listener's runproc role, the `gate.farm` config keys, and the tied child moved into `internal/gaterun`.

- Scope guard deviations: `internal/gatecli/cli.go`, `internal/gateslot/config.go`.
- Pattern departures: none.
- Renames: none.

## 05-gaterun-guards

The watchdog, memory guard, process cap and cap lines moved behind `gaterun.RunCommand`.

- Scope guard deviations: `internal/gatecli/cli.go`, `internal/gaterun/stops.go`.
- Pattern departures: none.
- Renames: none.

## 06-gaterun-prebuild-stray

The prebuilt lym and stray-file check moved into `internal/gaterun`, each tier attempt run through an executor seam,
and `internal/farmwire` created with its proofs, messages, authenticated connection and run mux.

- Scope guard deviations: `internal/farmwire/conn.go`, `internal/farmwire/conn_test.go`, `internal/farmwire/heartbeat.go`, `internal/farmwire/pairing.go`, `internal/farmwire/pairing_test.go`, `internal/farmwire/proof.go`, `internal/farmwire/proof_test.go`, `internal/gatecli/executor.go`, `internal/gatecli/executor_test.go`, `internal/gatecli/tierrun.go`, `internal/gatecli/tierrun_test.go`.
- Pattern departures: none.
- Renames: none.

## 10-selfexec-farm-binary

`lymfarm` found beside `lym`, the farm's serve mode, the `lymfarm` program and its test build,
the caller-side listener, and deploy building and installing `lymfarm`.

- Scope guard deviations: `internal/farmlisten/accept.go`, `internal/farmlisten/run_test.go`, `internal/farmlisten/server_linux_test.go`, `internal/farmlisten/state.go`, `internal/farmlisten/support_test.go`, `internal/farmserve/dial.go`, `internal/farmserve/pairings.go`, `internal/farmserve/serve.go`, `internal/farmserve/serve_test.go`, `internal/testkit/lymbin/farm_linux.go`.
- Pattern departures: none.
- Renames: none.

## 15-gate-farm-listen

`lym gate farm listen`, the farm in `lym gate status`, `lym gate farm pair`, the `PATTERN-cli-cobra` change,
and the Septim trial board note.

- Scope guard deviations: `internal/gatecli/farm.go`, `internal/gatecli/farm_integration_linux_test.go`, `internal/gatecli/farm_test.go`, `internal/gatecli/pair.go`, `internal/gatecli/pair_integration_linux_test.go`.
- Pattern departures: none.
- Renames: none.
