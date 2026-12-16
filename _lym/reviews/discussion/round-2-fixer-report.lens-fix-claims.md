```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: checked each sentence the fix added or rewrote against the code at HEAD.

- **MEDIUM**, D10 Bound, new sentence: "the operator runs `lym-farm-setup.cmd` again as administrator, which points both ports as at setup."
  The way forward depends on the setup script pointing the discovery port as well, and nothing in D9 or D10 says it does.
  D10 has only the logon task repoint "the SSH port and the discovery port (D12)", and the task retries the tailnet-address read for up to ten minutes after the SSH port is up.
  The D9/D10 tier0 criterion likewise says "its logon task repoints both ports", not the script.
  Today's script (`internal/gatecli/farmssh.go:263`) proxies only the SSH `{port}`, on `listenaddress=0.0.0.0`.
  So the claim that rerunning the script restores both ports has no basis in the record or the code.
  Either D9 needs to say the script itself points both ports, or the way forward should name running the `lym farm logon` task again elevated.

- **LOW**, D10 Bound: "the task shows netsh's refusal in the `lymfarm SSH` window".
  D10 describes that window as the minimized one that keeps the distribution running.
  Nothing in the record routes the proxy step's output into it, and a minimized window is easy to miss.
  Today the proxy step runs in its own `powershell -Command` (`internal/gatecli/farmssh.go:263`), apart from that window.
  The sentence states a behaviour that no other part of the design provides.

- **LOW**, D8, new sentence: "the refusal names a reboot of the farm machine, or `wsl --shutdown` on the Windows host of a WSL farm, as the step that frees parked ports."
  That `wsl --shutdown` gives the distribution a new `/proc/sys/kernel/random/boot_id` was not verified; it rests on WSL 2 restarting its VM kernel.
  Unlike the sshd claim next to it, the record does not mark it as unverified.

- **LOW**, D12 Rationale: "`Tags` … which the status JSON omits when empty".
  The field is `Tags *views.Slice[string]` with `json:",omitempty"`, as the web-fetch report quoted it from `ipnstate.go`.
  `omitempty` on a pointer omits it only when the pointer is nil, so a non-nil empty slice would still print.
  `PeerStatus.IsTagged` checks both nil and length, so discovery's rule holds, but the parenthetical fact is slightly overstated.

These claims hold:
- `Port` in the drop-in replaces sshd's default of 22 (`sshdDropInText`, `internal/peerengine/setup.go:164`).
- `RevokedPeer` records no boot, so the "earlier build" clause is consistent (`internal/peerengine/record.go:58-66`).
- The sshd(8) `permitlisten` quote matches the local man page.
- The systemd.service(5) quotes match systemd 259's man page.
- The Tailscale `Node.User` quotes match the fetched v1.106.4 source.
- The PATTERN-test-stand-ins bullet passes the 280-rune cap (`lym loom validate-discussion` returned `ok: true`).

Calls:
- Grepped `internal/` and `cmd/` for `portproxy` and `2222`, because my context did not hold the Windows script's port-proxy code that the D10 way forward relies on.
- Grepped `cmd/lym/farmownuser.go` and `internal/farmserve` for exit codes, because my context did not hold the own-user server's exit statuses that `RestartPreventExitStatus=` names. They exist: `farmExitMachine`, `farmExitBinary`, `farmExitRestart` and `farmExitFailure`.

I created no throwaway repository.
