```yaml
lens: bound-breaker
outcome: reported
```

The bound-breaker lens attacked the record's bounds, guarantees and claims about existing code. One claim breaks badly, two more are broken or unproven, and the rest hold.

**Claims attacked**
1. D8: sshd never runs the farm user's `lym` as root (`AuthorizedKeysCommandUser` in `Match User`, root-owned wrapper) — held.
2. D8 bound: a compromised farm user's printed key lines reach its own account alone — held, since the drop-in sets `GatewayPorts no`, `AllowStreamLocalForwarding no` and `AllowTcpForwarding remote` globally.
3. D8: the farm user cannot write the policy — held (operator-owned 0755 directory, 0644 file, `setup.go` `renderSetupScript`).
4. D8: once the drop-in is in place, a revoke frees its ports at once and an open `forward` closes within a minute — **broken** (F-a).
5. D8 with D9: on a machine whose root step predates D8, a revoke keeps its ports parked — **broken in mechanism** (F-b).
6. D9: a root step never executes a file the farm user can write — held for the peer setup script (the install and the keys check run through `runuser -u` as the farm user).
7. D10: the logon task runs nothing inside the distribution as root — **contradicted by the steps it keeps** (F-c, LOW).
8. D10: lingering for one's own user needs no root by default — held: `pkaction` shows implicit any, inactive and active all `yes`.
9. D10: the own-user server takes a new `lym` by replacing its process, so the unit's main process stays — held: `cmd/lym/farmownuser.go` runs `syscall.Exec` in the outer starter on `farmExitRestart`.
10. D10/D11: an own-user server never drains and its start hands nothing over — held: `serveHeld` returns `ErrRunning` before `handOff` when `opts.OwnUser != nil` (`serve.go` 245–249).
11. D12: only machines of the operator's own tailnet user get an answer — **broken through a same-user subnet router** (F-d).
12. D12: the caps mean no address evicts another's offer — held off WSL; the WSL case is stated.
13. D12: expiry never removes a key that an approval or a handed-out token uses — **broken for the other machine's approval** (F-e).
14. D12: `lym peer offer` for a peer removes its key's mark — held: the verb takes `<machine>` (`peercli/cli.go:146`).
15. D13: both machines show the same code, the pin leaves it unchanged, and a middle machine needs about 2^65 hashes — held: 26×5 = 130 bits, and the middle machine controls both keys, so it is a birthday search.
16. D13: two pending offers under one name make `approve` refuse — held; a same-user impostor can force the token flow, and the record names that way forward.
17. D6/D8: the container's wrappers run the test binary as the farm user — **unproven, likely broken** (F-f).
18. D11: a run under a strand starts only what the record allows, and D15 is bounded the same way — held.
19. D1: `go install …@version` refuses a module with `replace` directives — held (documented Go behaviour, not re-run).

**Findings**

- **F-a** — BLOCKING, design, `_lym/discussion/decision-record.md:197`
  - Summary: D8 says a revoke frees the revoked peer's ports at once, because the keys command reads the policy at each login and the entry's `forward` word rechecks it each minute. A revoked peer whose connection is already open keeps its reverse-forward listener with no recheck.
  - Counterexample:
    - Before the revoke, the peer's client logs in with `ssh -N -R localhost:P:…`. It opens no session channel, so the forced command `lym farm entry <peer> forward` never runs. sshd checked the key and `permitlisten` only at login and at the `tcpip-forward` request.
    - After the revoke, the listener on P lives as long as the client keeps the connection. `ClientAliveInterval` only ends a dead client.
    - A peer approved next on P cannot listen there, and the farm's dial to the pinned loopback port reaches the revoked machine.
    - Today's parking (`dropAppliedRevokes`, `setup.go:83`) is what keeps P out of a new approval, and D8 drops it.
  - Evidence: `internal/farmserve/entry.go:30` (`forward` holds only while a session's stdin stays open); `internal/peerengine/setup.go` `sshdDropInText` and `authorizedKeysText`.

- **F-b** — MEDIUM, consistency, `_lym/discussion/decision-record.md:201` (with D9 at `:230–231`)
  - Summary: D8 keeps ports parked "as today" on a machine whose root step predates the drop-in. Today that parking means a revoke raises `record.Setup` and `dropAppliedRevokes` compares each entry's `Setup` with the old applied file. D9 stops revokes raising the revision and moves the new revision to a new file name. A revoke on such a machine then gets a `Setup` that the old applied file already reaches, so `dropAppliedRevokes` frees its ports at once.
  - Gap: the record never says what a parked entry is compared with. The D8/D9 criterion asserts the behaviour without the mechanism.
  - Evidence: `internal/peerengine/setup.go:83–100`; `Setup++` sites at `record.go:182,333,395,427`.

- **F-c** — LOW, consistency, `_lym/discussion/decision-record.md:248,253`
  - Summary: D10 keeps today's keeper window and address read, which both run as root inside the distribution, while saying the task "runs nothing inside the distribution as root". The D9/D10 tier0 criterion would fail on those steps unless they move to another user. Nothing farm-user-writable runs, so this is wording against criterion.
  - Evidence: `internal/gatecli/farmssh.go:258` (keeper `wsl.exe -u root -e sleep infinity`) and `:263` (`wsl -u root -e hostname -I`).

- **F-d** — MEDIUM, design, `_lym/discussion/decision-record.md:315,339`
  - Summary: the `UserID` check admits any device behind a subnet router the operator's own tailnet user runs. With Tailscale's default source NAT on subnet routes, that device's connection arrives from the router's tailnet address, which status lists as a same-user peer. Such a LAN device learns the machine's hub origins and can fill pending offers and marked keys, which D12's bound says only the operator's own machines can do.
  - Evidence: D12's own rule text; the record states nothing about subnet routes.

- **F-e** — MEDIUM, design, `_lym/discussion/decision-record.md:332–333`
  - Summary: D12 keeps the key when a cap pushes an offer out, "since the other machine may have approved it already". Expiry deletes a marked key with no such guard, and that hazard is the same.
  - Counterexample: X approves Y's offer, pinning Y's key for X. Y's operator has not approved yet, so the key stays marked on Y. X is then offline for 7 days. X's offer expires on Y and Y deletes its key for X. X's approval now names a key Y no longer holds, and the record's bound mentions only the flood case.
  - Evidence: the record lines cited; `peerKeyFileName` and `ensurePeerKey` (`offer.go:151–185`) keep one key file per peer name.

- **F-f** — MEDIUM, design, `_lym/discussion/decision-record.md:153–163` (D6), criterion at `:495–497`
  - Summary: D6's root-owned wrappers execute the test binary, and D8's criterion needs the keys command to run as the farm user inside the container. The test binary and the run directory sit under directories created 0700 and owned by the test user, which the namespace maps to root. A farm user on a subordinate id cannot traverse them, so the exec fails.
  - The support log's experiment logged in as root through a bound `shadow` and never ran a keys command as a non-root `AuthorizedKeysCommandUser`. The record's premise is therefore unobserved, and it names no readable copy of the binary.
  - Evidence: `internal/lymtemp/run.go:51` and `root.go:43` (0700 run directories); support log Turn 3, step 3.

**Tool calls**
- `pkaction` on `org.freedesktop.login1.set-self-linger`, plus a grep of the `lym peer offer` signature: to check D10's linger claim and D12's mark-removal claim against data my context lacked.
- grep of `internal/lymtemp` directory modes and `internal/farmserve/entry.go`'s `forward` word: to check D6's exec path and D8's recheck path one hop past the manifest.

No throwaway repositories created.
