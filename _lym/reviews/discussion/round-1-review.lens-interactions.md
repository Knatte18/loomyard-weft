```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked the record's decision pairs against one another, then checked its acceptance criteria and constraints against the decisions they touch.

**Pairs checked**
- D1 revoke × D5 forced-command line: **broken.** Revoke removes the line on the wrong machine.
- D2 offer token × D5 "offer says it serves in own-user mode" × D4 `serve on --own-user`: **broken.** The token has no such field, and the order of steps leaves no line installed.
- D3 carry-over × D1 live-link rule (both records name each other): **broken.**
- D3 carry-over × D4 per-lease policy file, keyed by origin: **broken.**
- D3 carry-over × D1 revoke: **broken.** The carry-over survives a revoke.
- D3 carry-over × declared `PATTERN-gate-farm` text ("both machines approving it for the hub"): **broken.**
- D4 per-peer caps and hubs × D6 one farm user shared by every peer × D1 server-side approval: **broken.** The server has no peer identity to check.
- D4 hub list (the serving side's acceptance) × D5 relay check ("the sender's record … approve for it"): **broken.** The relay reads the acceptance in the wrong direction.
- D4 slot caps × D7 keep-off with no fallback ("a run no peer can take fails"): **broken.** It is unclear whether a full peer means the run fails or waits.
- D4 `serve off` × D6 own-user start ("started by `lym machine start` while serving is on"): held.
- D3 switch × D7 keep-off (switch off or empty peers means the run stays here; keep-off only moves to D3's peers): held.
- D7 placement × D4 reported cap (the `auto` chooser weighs the per-peer cap): held.
- D5 one connection per live peer × D3 drop of the one-farm rule: held.
- D6 own-user install × D9 releases over links (a shared machine-wide lock, restart after drain): held.
- D5 relay "farmwire only" × D9 release frames: held.
- D2 release-key check × D9: held.
- D8 status record × D6 home mask: held, since every runner masks the record.
- D1 `lym peer list` unknown names × D3 `gate.farm.ssh` counted as first peer: held.
- Constraint `PATTERN-lym-files` × D4 policy file × D8 status record: held at this level.
- Acceptance criteria D1/D3/D4 × D3 carry-over: they pin "runs on that farm as before" but not how carry-over ends, or that revoke ends it. Folded into finding 2.
- Acceptance criterion D5 × D1 revoke-removes-line: nothing pins it. Folded into finding 3.

**Findings**

1. **BLOCKING (design), D4 × D6 × D1 — a farm-user server cannot tell which peer a lease comes from, so the per-peer bounds do not hold.**
   - D6 runs every peer as "the one farm user of today, shared by every peer".
   - D4 bounds leases per peer (hub list, cap), and D1 says "a server takes a run only from a peer its own record approves for that run's hub".
   - Today's pairing, which reaches the server over the login, names only `Hub` (a short name), `Token`, `SHA256`, `InstallDir` and `Candidates`. It names no machine and no origin (`internal/farmwire/pairing.go:65-77`). Every peer logs in as the same user and runs its start script there (`pattern/PATTERN-lym-release.md:28-29`).
   - No decision says how the server ties a pairing or lease to a peer. With a shared login, peer A can register a pairing under peer B's identity, or read B's stored pairings (`internal/farmserve/pairings.go`, one file per hub in the farm user's state). That gets past B's caps, B's hub list and a revoke of A.
   - Fix: state how the server gets a peer's identity that the shared user cannot forge, or drop the shared user, and bound it in D4 or D6.

2. **BLOCKING (design), D3 carry-over × D1, D4 and the declared `PATTERN-gate-farm` text — the carried-over farm breaks the both-sides rule, and nothing ends it.**
   - D3: "Septim's existing pairing for the hub counts as its acceptance under D4 at the machine's slot count until the operator approves that peer anew".
   - D1: "A link is live only while both machines' records name each other: a sender offers a run only to a peer its own record approves". Under carry-over, neither Neve's nor Septim's record names the other.
   - The declared PATTERN text requires "both machines approving it for the hub".
   - D4's policy file keys hubs by origin, while the existing pairing carries only a short name (`internal/farmwire/pairing.go:66`). The record itself rejects short names because "a shortname can differ between machines" (`support-log.md:84`). So the server has no origin to match the carried-over pairing against.
   - `lym peer revoke septim` is not "approves anew", so by D3's wording the carried-over acceptance survives a revoke (`decision-record.md:33,67`).
   - Fix: state which rule the server and the sender apply to a carried-over pairing. State that a revoke or a `serve off` ends it. Square it with the PATTERN text, or make the carry-over an approval the operator gives once.

3. **MEDIUM (consistency), D1 × D5 — revoke removes the forced-command line on the wrong machine.**
   - D5 installs the line in the sender operator's `authorized_keys` (`decision-record.md:96,107`).
   - D1 says "On an own-user machine, D6, revoke also removes the forced-command line D5 installed" (`decision-record.md:34`). The own-user machine is the runner, which holds no such line.
   - Nothing says a sender's revoke removes it, and the D5 criterion does not pin that.
   - Fix: say that revoke on the machine that installed the line removes it.

4. **MEDIUM (design), D2 × D4 × D5 — the own-user signal is not in the offer, and its timing can leave the link never installed.**
   - D5 installs the line only "for a peer whose offer says it serves in own-user mode" (`decision-record.md:107`).
   - D2's token lists name, public key, SSH destination and release key, and no mode (`decision-record.md:50`).
   - D4 starts own-user mode only on a later `lym peer serve on --own-user` (`decision-record.md:82`). A machine that offers first and turns own-user on afterwards has no relay line on its senders, and no step reinstalls it.
   - Fix: add the mode to the token and state how a later `serve on --own-user` reaches the senders, or require the mode before the offer.

5. **LOW (consistency), D4 × D5 — the relay checks the sender's record for the wrong direction.**
   - D5 refuses a hub "that the sender's record does not approve for it" (`decision-record.md:97`).
   - D1 and D4 keep a per-hub approval in the record only as what this machine accepts to run from the peer (`decision-record.md:29,78`).
   - Read literally, Neve would refuse its own hub unless Neve also accepts that hub's runs from OSL46. The sender's per-hub allowance is D3's `gate.farm.peers`.
   - Fix: name the check, `gate.farm.peers` plus the peer being approved.

6. **LOW (consistency), D4 × D7 — the record does not say what happens to a kept-off row's run when every connected peer is full.**
   - D7 says "a run no peer can take fails" (`decision-record.md:133`).
   - D4's caps (default 1) make full peers the common case, and the `farm` mode waits for a slot (`decision-record.md:129`).
   - Fix: say whether a kept-off run waits for a peer slot or fails only when no listed peer is connected.

Tool calls:
- Read `internal/farmserve/pairings.go` and the `farmwire.Pairing` type: my context lacked what a stored pairing names (hub short name, no machine, no origin), which findings 1 and 2 needed.

No throwaway repositories were created.
