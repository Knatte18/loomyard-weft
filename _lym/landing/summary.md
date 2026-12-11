# Reach the gate farm over outbound SSH alone

The farm server dials the hub's listener on the caller's machine, so the caller has to accept an inbound TCP connection on the listener's port.
A managed work laptop whose firewall the operator cannot open can still reach the farm machine over SSH, but it never accepts that connection, so it could not use the farm at all.
This change adds an SSH transport that carries the farm's connection inside an SSH session the caller opens.
With it, the caller needs only outbound SSH.
The SSH transport is an option beside the direct dial, never a replacement.
A machine that accepts inbound connections, such as one on a tailnet, keeps the direct dial.

## What changes

- **Config.** `gate.farm.transport` is a new machine-layer key.
  It is `direct` in the template, and `ssh` turns the new transport on.
  The load refuses any other value.
  Its category is Machine, so only the machine layer or the hub file sets it.
- **Listener (`internal/farmlisten`).** `Options.Forward` asks the listener to keep an SSH session for as long as it runs.
  The session prints `ForwardReadyLine` once its reverse forward holds, and it holds while its stdin stays open.
  When a session ends, the listener waits and starts another.
  The wait starts at a second and doubles up to `farmwire.RedialBackoffCeiling` while no session's forward holds, which is how the farm server's dial loop backs off.
  After `forwardAttempts` sessions in a row whose forward never held, the listener gives up and drains, and a later gate call starts a listener that tries again.
  This caps the attempt count of a loop that spawns a process.
  The state record carries `forward` (destination, `up`, `since`, `cause`).
  While no farm is connected, `State.DownReason` returns the cause of the forward's last ended session, with its way forward.
- **Decisions (`internal/farmcore`).** `ListenRefusal` refuses to serve when the transport is `ssh` and `gate.farm.ssh` is empty.
  `ListenerDrain` drains the listener once the SSH destination the config names differs from the one it keeps.
  That covers turning the transport on, turning it off, and moving the destination.
- **CLI (`internal/gatecli`).**
  - `farmForwardCommand` builds `ssh -R 127.0.0.1:<port>:<listener host>:<port>` with `BatchMode`, `ExitOnForwardFailure` and `ServerAlive*`.
    Its remote command is `echo <ready line>; exec cat >/dev/null`.
    sshd answers the forward request before it starts the command, so the ready line follows a forward that holds.
    A listener on the wildcard host is reached at this machine's loopback.
  - Under `ssh`, the farm's one candidate address is the listener's port on the farm machine's own loopback.
    That holds in the pairing a start hands the farm and in the candidates the listener sends.
    The farm still dials out, so `farmserve` is unchanged.
  - Under `ssh`, a first `lym gate farm pair` binds the listener to `127.0.0.1` instead of `0.0.0.0`.
  - Under `ssh`, a start waits a bounded time for the forward to hold before it starts the farm's server, because the server's start script fetches the `lymfarm` binary through that forward.
    A forward that does not hold makes the start refuse and name its cause.
  - `startFarmListener` treats a live listener whose forward differs from the config as stale, the same way it treats an address or token change.
  - `lym gate status` adds a `forward` object.
- **Setup script.** The farm machine's setup script now authorizes each key under `restrict,port-forwarding`, where before it used `restrict`.
  It replaces the line an earlier setup wrote for the key, so an existing farm gains forwarding the next time the script runs.
  sshd gets `GatewayPorts no`, so a remote forward binds only the loopback.
  It also gets `ClientAliveInterval 15` and `ClientAliveCountMax 3`, so a session dropped by sleep or a network change frees its forward's port in under a minute and the next session can bind it.
- **Docs.** `docs/gate-farm.md` gains a section "Reaching the farm over outbound SSH alone".
  The package docs of `farmlisten`, `gateslot` and `gatecli`'s Farm section, the overview, and the gate-farm pattern background are updated to match.

## Design decisions

- **The forward's port on the farm machine is the listener's own port.**
  The farm needs to know the address before it connects, and a port that sshd allocates (`-R 0`) would change at every reconnect, so every reconnect would need a fresh pairing handed to the farm.
  Bound: another hub or process on the farm machine may already hold that port.
  The forward then fails, and its cause gives the way forward: unset `gate.farm.listen` and pair again, which picks another port.
- **Forwarding is allowed for every paired key, whatever the transport.**
  The setup script is one per farm machine, shared by hubs that may use either transport.
  The key already gets a shell as the farm user, so forwarding grants nothing a shell cannot already do.
  `GatewayPorts no` keeps remote forwards off every network.
- **Readiness comes from the remote command, not from parsing ssh's debug output.**
  The ready line depends on how the SSH protocol orders messages, not on ssh's log wording.
- **The forward's cause carries ssh's stderr verbatim.**
  The code does not interpret it, so its way forward names both likely causes: a farm machine whose setup predates forwarding, and a port already held there.

## Tests

- `farmcore` gets new table rows: a listener refused for `ssh` with no destination, and a drain when the transport is turned on, when the destination moves, and no drain for the same destination.
- `gateslot` gets machine-layer rows: `transport: ssh` is decoded, and an unknown value is refused.
- `farmlisten` gets `DownReason` rows for a forward that holds, one that has not held yet, and one whose session ended.
  A tier1 test, `TestRunKeepsItsForwardSession`, runs the listener with a shell command in place of ssh.
  It checks that a session printing the ready line is recorded as up with a time.
  It checks that a session that exits is recorded with its exit status and stderr.
  Because `Run` returns only after the session has ended, the test also shows the session ends with the listener.
- `gatecli` gets rows for the farm's loopback candidate under `ssh`, for the loopback fallback host in `pickListenAddress`, and for the forward drain cause and the status `forward` object.
  New tests check `farmForwardCommand`'s `-R` value for wildcard, one-host and IPv6 listeners, and the setup script's new authorize and sshd lines.
- No test drives a real ssh or sshd.

## Merge danger

**Door:** two-way
**Blast radius:** farm
