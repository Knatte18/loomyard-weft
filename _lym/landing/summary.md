# Reach the gate farm over outbound SSH alone

The farm server dials the hub's listener on the caller's machine, so the caller has to accept an inbound TCP connection.
A managed work laptop whose firewall cannot be opened can reach the farm machine over SSH but never accepts that
connection, so it could not use the farm at all.

This change adds an SSH transport: the listener keeps an SSH session to the farm machine,
and the session's reverse forward carries the farm's connection, so the caller needs only outbound SSH.
It is an option beside the direct dial, which stays the default.

## What changes

- **Config.** `gate.farm.transport` is a new machine-category key, `direct` in the template; `ssh` turns the transport on.
  The load refuses any other value.
- **Listener (`internal/farmlisten`).** `Options.Forward` asks the listener to keep an SSH session while it runs.
  A session that ends is followed by another, after a wait that starts at a second and doubles up to
  `farmwire.RedialBackoffCeiling` while no session's forward holds.
  After `forwardAttempts` sessions in a row whose forward never held, the listener drains,
  and a later gate call starts one that tries again.
  `forwardWaitDelay` keeps a process that ssh started, and that holds its pipes, from holding up the listener's end.
  The state record carries `forward` (destination, `up`, `since`, `cause`),
  and while no farm is connected the down reason says why the forward does not hold.
- **Decisions (`internal/farmcore`).** `ListenRefusal` refuses to serve when the transport is `ssh` and `gate.farm.ssh`
  is empty.
  `ListenerDrain` drains the listener once the config's SSH destination differs from the one it keeps,
  which covers turning the transport on or off and moving the destination.
- **CLI (`internal/gatecli`).** Under `ssh`:
  - the farm's one candidate address is the listener's port on the farm machine's own loopback;
  - a first `lym gate farm pair` binds the listener to `127.0.0.1` instead of `0.0.0.0`;
  - a farm start first waits a bounded time for the forward to hold, because the farm fetches the `lymfarm` binary
    through it, and refuses with the cause when it does not.

  A live listener whose forward differs from the config is replaced, and `lym gate status` adds a `forward` object.
  The farm still dials out, so `farmserve` is unchanged.
- **Setup script.** The farm machine's script authorizes each key under `restrict,port-forwarding` instead of `restrict`,
  replacing the line an earlier setup wrote for that key.
  An existing farm gains forwarding only once `lym gate farm pair` has written the script again and it is run there.
  sshd gets `GatewayPorts no`, so a remote forward binds the loopback alone,
  and `ClientAliveInterval 15` with `ClientAliveCountMax 3`,
  so a dropped session frees its forward's port in under a minute.
- **Docs.** `docs/gate-farm.md` gains "Reaching the farm over outbound SSH alone".
  Package docs, command help, the overview and the farm and daemon-wakeup patterns follow,
  and the daemon-wakeup scan now reads `internal/farmlisten/forward.go`.

## Design decisions

- **The forward's port on the farm machine is the listener's own port.**
  A port that sshd allocates (`-R 0`) would change at every reconnect and need a fresh pairing each time.
  Bound: another hub or process on the farm machine may already hold the port.
  The forward then fails, and its cause says to unset `gate.farm.listen` and pair again, which picks another port.
- **Every paired key is allowed forwarding, whatever the transport.**
  One setup script serves every hub on the caller's machine, and hubs may use either transport.
  The key already gets a shell as the farm user.
- **Readiness comes from the session's remote command, not from ssh's log wording.**
  sshd answers the forward request before it starts the command, so the ready line follows a forward that holds.

## To check by hand

- No test drives a real ssh or sshd.
  Not run: pairing under `ssh` against a farm machine, running the new setup script there,
  and reconnecting after a network drop or a sleep.
  With a shell command in place of ssh, a test covers two cases: a session that prints the ready line is recorded as up,
  and one that exits has its exit status and stderr recorded.
  No test covers the reconnect, the doubling wait, giving up and draining, or a farm start's wait for the forward
  (`awaitFarmForward`).
- Switching back to `direct` leaves a loopback-bound listener (`internal/gatecli/pair.go`, `docs/gate-farm.md`).
  A first pairing under `ssh` writes `127.0.0.1` to `gate.farm.listen`, and under `direct` the farm cannot reach it.
  The code keeps that host; the doc says to unset `gate.farm.listen` and pair again, or to pass `--listen`.
  Check that a documented step is enough.
- The new machine-layer key makes a revert incomplete (`internal/gateslot/template.yaml`).
  A build without this change refuses a machine layer that sets `gate.farm.transport`,
  so the key has to be removed from `gate.machine.yaml` on each machine that set it.
- A revert also leaves forwarding allowed on a farm machine that ran the new setup script
  (`renderFarmSetupScript` in `internal/gatecli/farmssh.go`).
  The earlier script adds a key's line only when the key is absent,
  so `restrict,port-forwarding` stays until `authorized_keys` is edited by hand there.
  The door below is `one-way` for this and for the machine-layer key.

## Merge danger

**Door:** one-way
**Blast radius:** farm
