```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each claim and bound the record states (D1–D10 and the Constraints) with concrete counterexamples.

**Claims attacked**

- D3 bound "a machine outside the hub's peers never receives the hub's code": **broken** (F1).
- D4 bound "the security bound is the approval of the peer and the runner's confinement": **broken** (F1).
- D6 / Rejected alternative "one farm user shared by every peer, since namespaces isolate runs": **broken** (F1). Namespaces confine runs, not the peers' SSH logins.
- D1 "a link is live only while both machines' records name each other", and Goal "two machines work together only after each has approved the other": **broken** by D3's carry-over (F2).
- D1 "revoke removes the peer; no lease from or to it starts after": **broken** for a carry-over peer (F2).
- D1 "on an own-user machine, revoke also removes the forced-command line D5 installed": **broken** (F3). The line lives on the sender, which is not the own-user machine.
- D5 "approve writes the line only for a peer whose offer says it serves in own-user mode": **broken** (F4).
- D6 "a run sees … nothing of the operator's", and its Bound that only world-readable files outside home stay readable: **broken** (F5).
- D6 "so no root step runs" (RAM root in its own user namespace): **broken** (F6).
- D6 "start probe refuses own-user mode where unprivileged user namespaces are off, naming the kernel setting": **held** as fail-closed. Weak as a bound on OSL46 (F7).
- D1/D2 "verbs refuse inside a tent" as the guard that the orch "never approves": **broken** where tenting is `n/a` or off (F8).
- D7 "placement weighs connected peers alone, so a peer that is down costs no dial wait", together with keep-off "a run no peer can take fails": **broken** at listener start (F9).
- D4 policy file "the operator's verbs write and the farm user reads": **unbounded** (F10).
- D5 relay checks only the peer list and record approval: **partly broken** (F11). It sends a pairing token for a hub whose `gate.farm.enabled` is off.
- D5 "`restrict` plus forced command grants no shell, pty or forward": **held** per sshd(8) `restrict` semantics. Not pinned in the record; that is the handler's unpinned-fact check.
- D2 token "holds only public data", and approve refusing a differing release key: **held** (`internal/lymrelease/doc.go` pin/key rule; `internal/machinecli/release.go:21-25` tent refusal).
- D4 "bounds the sum by the caps it grants": **held**. The peers' total stays inside the farm slot count.
- D7 "keep-off moves a run only to a peer D3 allows", and barred tiers run here: **held** (`internal/farmcore/placement.go:96-133`).
- D9 "a peer of another build takes no runs", releases verified by pin: **held**.
- Constraint "`PATTERN-lym-release` holds unchanged; D9 adds no channel": **held**. The relay carries `farmwire` alone.
- D6 "unprivileged user may mount tmpfs in a user namespace": **held**. The runner already starts nested in its own user namespace and lays tmpfs masks there (`internal/farmserve/launch_linux.go:24-27`, `internal/farmserve/launch.go:131-137`).

**Findings**

- **F1 — BLOCKING, design.** Location: D6 farm-user mode, D3 Bound, D4 Bound.
  - Every approved peer gets arbitrary commands as the one shared farm user. With that, it can read and tamper with other peers' hubs' code and results in the shared RAM root.
  - The farm user's `authorized_keys` line is `restrict,port-forwarding <key> lymfarm` with no forced command (`internal/gatecli/farmssh.go:298`), so a key can run any command.
  - The RAM root is the fixed `/srv/lf` (`internal/lymdirs/dirs.go:595`). Its tree and build stores are owned by that same user (`internal/farmserve/ramroot.go` `makeStores`, 0700).
  - Counterexample: hub H on Neve lists only `[septim]`. OSL46 is approved on Septim for its own hubs. OSL46 runs `ssh lymfarm@septim tar c /srv/lf` and receives H's code, or rewrites a store between runs, so H lands on a wrong result.
  - The record's farm-user revoke gap (D1 Bound) names only the revoked-peer case and misses this one for live peers.
  - Fix: per-peer forced commands on the farm user, or a farm user per peer. Otherwise state the bound plainly and narrow D3's claim.

- **F2 — MEDIUM, design.** Location: D3 carry-over.
  - Septim's existing pairing "counts as its acceptance under D4 … until the operator approves that peer anew".
  - Under it, neither machine's D1 record names the other, yet runs flow. That contradicts D1's live-link rule and the Goal's mutual approval.
  - No bound ends it: `lym peer revoke septim` finds no record entry, so the carry-over goes on. `serve off`, the hub list and the slot cap (it runs "at the machine's slot count", past D4's default of 1) do not reach it either, unless the policy file holds it, which D3 does not say.
  - Evidence: `decision-record.md` D3 and D1, lines 31-33 and 66-67.

- **F3 — MEDIUM, design.** Location: D1 revoke.
  - "On an own-user machine, D6, revoke also removes the forced-command line D5 installed." But D5 installs that line in the sender's `authorized_keys`, written by the sender's `approve` for an own-user peer (line 107).
  - When Neve, which is not own-user, revokes OSL46, nothing in D1 removes the line. OSL46 keeps an SSH login on Neve, held back only by `lym peer link`'s record check.
  - Fix: revoke removes the line on whichever machine wrote it.

- **F4 — MEDIUM, design.** Location: D5 Bound, D2.
  - `approve` writes the forced-command line "only for a peer whose offer says it serves in own-user mode". D2's token lists only machine name, public key, SSH destination and release key, with no serving-mode field.
  - D4 also lets own-user mode start later, through `serve on --own-user`, after the offer was taken. So the sender never learns of the switch and never installs the line.
  - The guard rests on a datum that has no carrier.

- **F5 — BLOCKING, design.** Location: D6 own-user isolation and its Bound.
  - The run executes under the operator's uid, so masking only `$HOME` leaves every operator-owned file outside home readable to the run, mode 0600/0700 included. Examples: repositories under `/srv` or `/data`, or on WSL `/mnt/c` with the Windows profile's SSH keys.
  - A farm-user run never had this exposure. The Bound claims only world-readable files stay readable "as for a farm user's run", which is false.
  - The existing Windows-drive and interop probes (`internal/farmserve/probe.go` `ProbeMachine`) would also refuse an operator's WSL distro. The record does not say whether own-user mode keeps them or drops them.
  - This breaks the D6 title: "never reaches the serving user's keys, logins or repositories".

- **F6 — MEDIUM, design.** Location: D6, "no root step runs".
  - The RAM root is the constant `/srv/lf` (`internal/lymdirs/dirs.go:595`). `openRAMRoot` calls `MkdirAll(dir)` before mounting (`internal/farmserve/ramroot.go`), and creating a directory under root-owned `/srv` needs root.
  - Any non-root path under the operator's home would sit under the home tmpfs mask that D6 lays over every runner, hiding the run's own tree.
  - The record names no own-user RAM root location, so the "no root step" claim stands unsupported.

- **F7 — LOW, design.** Location: D6 probe and Open risks.
  - Ubuntu since 23.10 also gates unprivileged user namespaces through `kernel.apparmor_restrict_unprivileged_userns`, besides `unprivileged_userns_clone`. Under it a namespace is created without capabilities, so the tmpfs mount fails.
  - On Neve (Ubuntu 26.04) `sysctl` shows `kernel.apparmor_restrict_unprivileged_userns = 0`, `kernel.unprivileged_userns_clone = 1`.
  - A probe "naming the kernel setting" that reads one sysctl misses the other. It still fails closed, so no run goes unmasked, but OSL46 may silently never serve.
  - The probe should be the existing runner start (`probeNamespaces`), not a sysctl read.

- **F8 — MEDIUM, design.** Location: D1 "verbs refuse inside a tent", D2 "the orch … never approves".
  - On a machine where tenting is `n/a` (OSL46, per the `tenting-na-without-landlock` record) or off, every agent session is untented.
  - There an agent can run `lym peer approve`, `lym peer serve on --own-user` or `keep-off`. `approve` also writes the operator's `authorized_keys` (D5).
  - The tent refusal guards nothing there, and the record states no other bound on agent-run approval.

- **F9 — MEDIUM, design.** Location: D7 keep-off with "connected peers alone".
  - A freshly started listener holds no peer yet (`internal/farmlisten/doc.go`: `FirstDialGrace`, `AwaitsFirstDial`). On OSL46, a sender with `transport: ssh`, the forward and the peer's dial take seconds.
  - So the first gate call of a kept-off Go hub after a listener start finds no connected peer and fails, by D7's "no fallback here". A wait would have succeeded.
  - The record bounds the wait for a peer that is down, but not for one that is still connecting.

- **F10 — LOW, design.** Location: D4 farm-user policy file.
  - The record says only "a directory the setup script makes once" and the farm user "reads" it. It states no owner or mode.
  - If the farm user, or a peer logged in as the farm user (F1), can write it, a peer can raise its own cap or add hubs.
  - The bound should state that the operator owns the file and the farm user can only read it.

- **F11 — LOW, design.** Location: D5 relay checks.
  - `lym peer link` checks only `gate.farm.peers` and record approval, then starts the listener and sends "the hub's pairing, its token included", without checking `gate.farm.enabled`.
  - A hub that is off but lists the peer still hands its farm token to the runner, against D3's "off, no tier run of the hub leaves the machine".
  - Code still stays home, since `RunBar` bars at `BarFarmOff` (`internal/farmcore/placement.go:98`).

**Tool calls**

1. Read `internal/gatecli/farmmachine.go` lines 28-110 and grepped the setup script's `authorized_keys` lines. The manifest lacked the farm-user key restriction that F1 rests on.
2. Grepped `internal/lymdirs` and `internal/farmserve/serve.go` for the RAM root path. The manifest lacked where the RAM root lives, which F6 rests on.
3. Ran `sysctl` for the userns settings and read `/etc/os-release`. Needed observed kernel-setting evidence for F7.

I created no throwaway repository.
