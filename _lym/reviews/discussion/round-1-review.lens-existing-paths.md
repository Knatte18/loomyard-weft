```yaml
lens: existing-paths
outcome: reported
```

Task: trace the record's changes against the existing paths that write, reset, reapply or read the same state (lens `existing-paths`).

**Paths traced**

- D1/D2
  - `lym machine start` for the server (`internal/machinecli/farmserver.go:28`) and the service (`:59`): survives, the record changes both to go by role.
  - `lym peer start` (`internal/peercli/start.go:192`): survives through D14.
  - The boot units: survive, since leave disables them.
  - The Windows script's last step, `lym peer start` (`windowssetup.go:153`): survives, since it starts nothing before a join.
- D3
  - Existing peer keys and records: survive, since the proof uses the key already held.
- D4
  - The logon task's other uses, step 6 of the Windows script and `schtasks /run`: **breaks** (F4).
- D6
  - The key line's `lym peer link` verb: survives.
  - Pairings stored on the farm, reloaded at each server start: **breaks** (F6).
- D7
  - The per-minute release share after a swap back: **breaks** (F1).
  - `lymrelease.Install` overwriting the operator's `lym` and release: **breaks** (F2).
  - `lym farm keys` of today's build with a hub-less entry: survives, but only while every other entry keeps a public key (F5).
  - The peer setup script and `release-install` stopping the server: survives, since the peer service starts it again.
  - The loopback login's first host key: survives, since `SSHCommand` uses `accept-new`.
- D8
  - Revoked-port parking: survives.
- D9
  - RAM root sizing and the Windows script's size check: survive, since the record re-bases both on the pool.
- D10
  - The choice of mail carrier and the Slack relay's trust: **breaks** (F3).
- D11
  - The key in the login script: survives, since a new pin makes the setup script lacking.
- D12
  - The hub walk and an older build's read: survive.
  - The machine layer's unset route: **breaks** (F7).
- D13
  - The restart by exec stays in the cgroup, the direct start is refused and `Keep` rewrites the unit at a join: all survive.
- D15
  - A release push between two old services, and a sender's deploy during the upgrade: survive.

**Findings**

**F1. BLOCKING, design, D7.** The release share undoes D7's swap back.
- After a failed start, the peer service puts the earlier release back through `release-install`. The operator's machine still holds the newer one, and "the farm user's server takes it from the release share, as today".
- The share is refreshed every minute. The restored server reads it at its start and takes any verified release with a serial above its stored one, unless it is refused. The login's install records no refusal.
- A release that passes its probe but does not serve is therefore taken again at once, and the farm loops between the two. Today the deploy only stops the sender's own resends, through its failed record.
- The record names no refusal mark and no withdrawal of the share.
- Fix: say that the peer service withdraws the share, or has the failed serial recorded as refused, before the swap back.
- Evidence: `lymnet/farmserve/peerservice.go:150-156`, `lymnet/farmserve/sharedrelease.go:21-29` and `:131-160`, `lymnet/peerengine/login.go:113-129`, `lymnet/farmlisten/deploy.go:618-624`.

**F2. BLOCKING, design, D7.** The peer service has no earlier release to put back.
- `release-install` needs the whole signed payload. The operator's side holds one release, and `Install` overwrites both the stored release and `lym`.
- The farm user's previous copy lies in its 0700 install directory, which the operator cannot read, and the login has no word that restores it.
- The kept copy that today's swap back uses lies on the sender (`peers/deploys/<peer>/kept`), and D7 ends sender deploys.
- At the first upgrade, today's build does the install, so new code cannot keep a copy beforehand either. That is D7's own case of a "stopped server of today's build".
- Fix: say where the earlier release is kept and from when, and what happens at the first upgrade, where none is kept.
- Evidence: `lymnet/lymrelease/install.go:88-133` and `:229-245`, `lymnet/farmlisten/deploy.go:93-99` and `:179-196`, `lymnet/peerengine/setup.go:369-370`, `lymnet/peerengine/login.go:124-128`.

**F3. MEDIUM, design, D10.** An automatic link takes trust away from a machine the operator approved for the Slack relay.
- D10 says the relay's `lym approve` "stays as it is". But mail to a machine goes over the link whenever the link carries mail, and the relay takes it otherwise or after two minutes. Both carriers deliver into one store, which keeps the first copy.
- Every link now carries mail. Once a Slack-approved machine links by itself, its orch's mail arrives first over the link and is stamped `untrusted`. The relay's later copy counts as a repeat and is dropped.
- The operator changed nothing, yet the trust is gone.
- Fix: state which stamp such a machine gets, for example that a `lym approve` counts on the link too, or that an unnamed link leaves its mail to the relay.
- Evidence: `pattern/PATTERN-agent-addressing.md`, section Across machines; `internal/creelengine/machineinbound.go:58-60` and `:108-127`; `lymnet/peerservice/meeting.go:34`.

**F4. MEDIUM, design, D4.** A status feed inside the logon task breaks the task's other uses.
- Today the task runs once and ends. Its command is also run inline as step 6 of the Windows script. `schtasks /run /tn "lym farm logon"` is the documented and probed way to re-point the ports after `wsl --shutdown`.
- If the command loops once a minute, step 6 never returns, so the script never records its run. The task also stays running, so a later `/run` is ignored under Task Scheduler's default for a running task, and the ports stay on the old address. I know that default from memory and did not check it.
- If the whole task repeats each minute instead, it deletes and re-adds the port proxies each time.
- Fix: say that the feed is a process or task of its own, apart from the logon steps.
- Evidence: `lymnet/peerengine/windowssetup.go:45-75`, `:127` and `:130-132`; `lymnet/farmserve/probe.go:29-31`; `docs/gate-farm.md`, sections on the peer setup script and on the settings the Windows script leaves alone.

**F5. MEDIUM, design, D7 and D15.** The claim that today's farm-user `lym` admits the machine's own entry holds only while every other entry keeps its key.
- D7 says no other machine's key reaches the farm user. The new policy must therefore leave out either the peers' keys or the peers.
- Today's `KeyLines` returns an error for the whole policy when any entry has an empty public key. If keys are dropped and entries kept, the old `lym farm keys` prints no line. The loopback login is then refused and the update never gets in.
- If the keys stay, foreign logins last until the farm user's `lym` is updated, which D7 does not say.
- Fix: state what the policy holds for the other peers until the farm user's `lym` is the new build.
- Evidence: `lymnet/peerengine/policy.go:126-139`, `lymnet/peerengine/setup.go:227-238`.

**F6. LOW, design, D6 and D7.** The farm server reloads its stored pairings at each start and dials their addresses.
- Each pairing today's build stored holds a token and the sender's TCP candidates, LAN addresses among them. D6 replaces that direct dial, and the first Constraint forbids it outside Tailscale or SSH.
- The record does not say that a new server drops these files, so an upgraded farm that keeps the reload keeps dialling them.
- Fix: say that the new server removes stored pairings.
- Evidence: `lymnet/farmserve/pairings.go:74-107`, `lymnet/farmwire/pairing.go:42-45` and `:88-89`.

**F7. LOW, consistency, D12.** The way forward misses the layer that usually holds these keys.
- All four keys are machine-category keys, and `lym gate farm pair` writes `listen` and `ssh` to the machine file. The existing texts and the warning for the retired `gate.farm.slots` therefore say `--layer machine --unset`.
- D12's `lym config gate --unset <key>` names no layer.
- Fix: have the warning name the layer of the file that holds the key.
- Evidence: `internal/gateslot/config.go:348-354`, and `retiredFarmSlots` in the same file.

**Tool calls**

1. `internal/creelengine/machineinbound.go`, `internal/creelcli/peermail.go` and a grep of `machinemail.go`: how a stamp and a carrier are chosen, where my context held only grep lines.
2. `internal/gateslot/config.go:300-470`, with greps of `configreg` and `configengine`: how a retired machine key is handled, which my context lacked.
3. `lymnet/peerengine/ssh.go`, `sshwords.go`, `lymnet/farmserve/pairings.go` and a grep for callers of the unit starts and kept releases: host-key handling, stored pairings and other starters, which my context lacked.

I created no throwaway repository.
