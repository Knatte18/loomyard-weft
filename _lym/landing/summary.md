# The caller brings the farm server up to its own build

A rebuilt `lym` now updates the farm server with no copy by hand, and a bad build never replaces a working server.

## What changes

At each connection the listener (`internal/farmlisten`) reads the SHA-256 of the `lymfarm` binary installed beside its `lym`.
The farm's Hello names the server's own build id.
When the two differ, the listener sends that binary in place of a Provision and reads the farm as down for the hub, so it leases no run of that farm.

The server (`internal/farmserve`) handles an update like this:

- It grants no new run to any caller while an update is pending, so active runs end within the longest run's timeout.
- It never grants a run to a caller whose build id differs from its own.
- It receives the binary in chunks into a file in its install directory and checks the SHA-256 it was asked for.
- Once no run holds slots and no provision runs, it runs the binary with `--probe` and checks that it prints the server's handshake version.
- On success it keeps its own binary as the previous one, puts the new one in place and re-execs it with `-swapped`.
  The restart keeps the pid, the namespaces and the RAM root, reads no pairing and serves the stored ones.
- The previous binary stays until the new server has connected to a caller once.
- A swapped start whose start probes fail puts the previous binary back and restarts as it.
- A failed probe keeps the old binary.
  The farm reads as down for that caller with the cause, until the caller's build changes.
- A farm takes at most one update per 10 minutes (`DefaultUpdateEvery`).
  The last swap's time and the refused build are kept in `update.json` in the install directory, so they survive restarts.
- A provision that arrives while an update is put in place waits for it, and fails if the server ends first.

`cmd/lymfarm` gains the `-swapped` start and a test-only `-test-fail-start <sha256>` flag.
`internal/farmwire` freezes `SwappedFlag` with the handshake and update frames, so a server of any build can pass it to a server of another.
`internal/lymdirs` names the update's temporary prefix and record file, and `internal/gatecli` passes the listener the `lymfarm` found beside `lym`.
When none is found, the listener logs it and does not bring the farm up to this build.
`docs/overview.md` and the package docs describe the update.

## Design decisions

- The update path runs only after a passed token proof, and it replaces only the server's own binary.
- Two callers of different builds swap the server at most once per 10 minutes.
  Each reads the farm as down while the other's build runs.
- A server that serves only its own build keeps every run's guards equal to its caller's.
- The handshake, the update frames and `SwappedFlag` are frozen.
  A change to them needs a new pairing, which the farm's down cause names.

## To check

- `internal/farmserve/update.go`, `swap`: the 10-minute bound counts only a successful swap.
  A probe that fails records the refused build but no time, so a caller whose successive builds each fail the probe is probed at once each time.
  Each probe waits for the active runs to end and holds every caller's new grants meanwhile.
  Either accept this and say so in the Update section of `internal/farmserve/doc.go`, or record the time before `u.probe` runs and add a `TestUpdateRefusal` row for it.
- The `tier1` update test in `internal/farmserve` (`update_integration_linux_test.go`) has not been run by hand against a real farm on the farm machine.

## Merge danger

**Door:** one-way
**Blast radius:** lymfarm
