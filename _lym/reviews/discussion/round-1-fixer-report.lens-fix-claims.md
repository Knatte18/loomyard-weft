```yaml
lens: fix-claims
outcome: reported
```

Task: check every claim the fix added or rewrote against the code at HEAD.

**1. MEDIUM: D10's own-user drain sentences, and the `D10: a farm server under the unit that drained…` criterion**
- **Summary:** they describe a drain and handoff that an own-user farm server never takes part in.
- **Changed text:** "Under the unit, a server that drained for one of another handshake version exits with a named non-zero status … the start that asked for the drain hands that server its pairing and never serves outside the unit."
- **Evidence:**
  - D10 gives a farm-server unit to own-user mode only.
  - `Run`'s doc in `internal/farmserve/serve.go` says: "A start in own-user mode reads no pairing either, and hands none over."
  - `serveHeld` returns `ErrRunning` for an own-user start that finds the lock held, before it reaches `handOff`.
  - Both drain triggers are in `answerHandoff` (`internal/farmserve/handoff.go:181` and `:184`), so only a handed pairing causes a drain. No own-user start sends one.
  - An own-user server takes a new `lym` another way. `Run` returns `ErrRestart`, the entered process exits 6, and the first process execs the installed `lym` (`cmd/lym/farmownuser.go`). The unit's main process therefore stays.
- **Consequence:** the named status, the pairing hand-over and the criterion pin behaviour that cannot occur. F11's premise took the farm user's handoff for the own-user server's.
- **Change:** drop the drain sentences and the criterion. State the release restart by exec instead, and that `Restart=on-failure` covers crashes.

**2. MEDIUM: D8, "a revoke or a narrowing approval frees the dropped ports at once, since the keys command reads the policy at each login"**
- **Summary:** the reason covers new logins only, and a live session keeps its forward.
- **Evidence:**
  - `RunEntry` in `internal/farmserve/entry.go` reads the policy once. The `forward` word then runs `io.Copy(io.Discard, in)`, which holds while stdin stays open.
  - Nothing in that path rechecks the policy, so a revoked peer's open SSH session keeps listening on its port.
  - `pinHubs` can give that port to another peer at once. That peer's forward then fails, or the farm dials the revoked peer's listener.
- **Note:** the "at once" wording predates the fix, but the fix restated it and repeated it in the D8, D9 criterion.
- **Change:** end the revoked peer's sessions, or keep its ports parked until its forward closes. Otherwise state this as a bound.

**3. LOW: D10, "with the exit status of a failed start probe excluded"**
- **Summary:** `RunningExit` is left out of the exclusion.
- **Evidence:** an own-user start that finds the lock held exits 3 (`internal/farmserve/ownuser.go:28`). A server started outside the unit, as `spawnOwnUserServer` does today, would make the unit's start fail. `Restart=on-failure` would then retry until systemd's start limit.
- **Change:** exclude that status too, or say how the first run takes over a server that is already running.

**4. LOW: D10's rationale, "names a password supplied at registration for the password logon type alone"**
- **Summary:** "alone" was never established.
- **Evidence:** the web-fetch report quotes only values 1 and 3 of the `Principal.LogonType` page, and says the page does not address whether the interactive token needs a password.
- **Change:** drop "alone" and say the page names that password for the password logon type.

**Claims that hold:**
- the setup revision counting approve, revoke, keep-off and serve changes
- the policy having no key today
- the record taking a change when the policy directory is missing
- the farm user owning its home directory
- the self-linger default of `yes`
- the `tailscale` field names
- the port proxy running elevated with a `listenaddress`
- Go provisioning reading one root `go.sum`
- 26 base32 characters being 130 bits, and about 2^65 hashes

No throwaway repository was created.

**Tool calls:**
- `internal/machinecli/farmserver.go` and `cmd/lym/farmownuser.go`: context held only part of the own-user start and exit paths.
- `internal/farmserve/entry.go` and the exit-code constants: context lacked how long `forward` holds and what the codes are.
- `internal/peercli/verbs.go` (`runServe`) and a grep for `go.sum` in `internal/farmlisten`: context lacked the serve verb's behaviour and the provisioning claim's source.
- `internal/farmserve/serve.go` (`Run`, `serveHeld`), `OwnUserServeArgs` and the drain call sites: context lacked how an own-user start meets a running server.
