```yaml
lens: fix-claims
outcome: reported
```

fix-claims: I checked that every claim the fix added or rewrote holds against the code at HEAD.

no findings

- In D5, the record says the forward command today builds `-R` as `127.0.0.1:<port>:<host>:<port>`. This holds: `internal/gatecli/farmssh.go:73` sets `loopbackHost = "127.0.0.1"`, and `farmForwardCommand` joins `loopbackHost` and the listener port as the listen half.
- The D5 Bound quotes sshd(8) `permitlisten`. It matches the OpenSSH_10.2p1 man text in context: ssh sends `localhost` when no listen host was given, and that name is treated differently from `127.0.0.1` and `::1`.
- The D5 Bound says the drop-in sets `GatewayPorts no` and that this binds remote forwards to loopback for the local host only. Both hold: `farmssh.go:266` writes `GatewayPorts no`, and the sshd_config(5) text in context says sshd binds remote forwards to the loopback address by default and that `no` keeps them available to the local host only.
- D4, D5 and D7 say the D1 record lies under the operator's user state dir. This agrees with D1, which says the record is "under the user state dir", and with `standalonestate.UserStateDir`, which derives that dir from the invoking user's home.

Tool calls:
- grep for `loopbackHost =` in `internal/gatecli`: my context showed the constant used but not its value.

No throwaway repository was created.
