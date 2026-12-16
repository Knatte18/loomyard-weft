# Support log — farm-own-boundary

## Interview

### Turn 1 — the board

Read the entry, the project `peer-machines`, its open members `peer-watch-relea-followup-e1f1b8` and `peer-machines-live-trial`, and `lym loom peers`.
No `Decision for farm-own-boundary:` note exists.
`peer-watch-relea-followup-e1f1b8` depends on this task and owns the farm user's server following the operator's release.
The peers `area-trial-sandboxes-round-3` and `tender-sandbox-hub-reach` touch no farm code.

### Turn 2 — exploration

Four subagents mapped the farm packages' imports, nested Go modules, today's peer onboarding and the farm's test infrastructure.

- The farm packages import `gaterun`, `gateslot`, `configengine`, `langtable` and a set of lym leaf packages; `gateslot` and `gatecli` import `farmwire` and `farmcore` back.
  No job interface exists; `gaterun.Attempt` is the natural cut.
- Go's internal rule is path-based: a nested module under lym's path can import lym's `internal/`, one with another path cannot.
  `./...` from the root omits a nested module with or without `go.work`; `go install …@version` refuses `replace`.
- Approval rewrites `peers/peer-setup.sh`, which root reruns after each change; no `AuthorizedKeysCommand`, discovery or boot restart exists.
  `gate.farm.slots` sizes the pool from the hub side while the approval caps each peer.
- No farm test uses a container or a real sshd; the binary-driven farm tests build `lym` to reach the server and runner entry points.

### Turn 3 — the sshd experiment

Ran a real sshd (OpenSSH 10.2p1) in an unprivileged namespace on this machine, in steps:

1. `--map-root-user` alone: refused, `/run/sshd` not root-owned; then the pre-authentication child failed `setgroups`.
2. With `--map-auto --setgroups allow` and a mode-755 tmpfs at `/run/sshd`: the locked root account refused the login.
3. With a bound `shadow` unlocking root: `AuthorizedKeysCommand` refused under `/tmp`, then under the host's `/run`, whose owners the namespace does not map.
4. In a chroot onto a tmpfs root with the system directories bound in: the login succeeded through the keys command's forced command.

D6 rests on these.

### Turn 4 — parent decision (ly:orch, creel #8728)

The parent recorded the operator's decision: part 1's module is lym's network module, holding every machine-to-machine part,
with the farm as one consumer beside creel's machine mail; the record is titled by the network module.
Answered that the farm server and sandbox go in as a consumer subtree of the same Go module, and that creel's machine mail stays on its Slack relay unless the parent says otherwise, listed under Open risks.

### Turn 5 — design picks

Settled D1 to D18 as auto-picks; see the question ledger.

### Turn 6 — lens review

Every lens returned a report; each is saved beside this log.

- board-scope 1 (creel machine mail, decision): kept as an Open risk for the parent.
- board-scope 2 (root step for later packages, decision): kept as an Open risk, cut to the question.
- board-scope 3 (follow-up task's premise): rejected; the Open risk on that task covers it.
- board-scope 4 (retitle): rejected; the parent's decision asks for it.
- leanness 1 (Open risk on serve-only orchs): fixed, cut.
- leanness 2 (Open risk restating D9): fixed, cut to the parent's question.
- leanness 3 (Auto-mode assumptions repeat decisions): fixed, made pointers.
- leanness 4 (notes pointer to the support log): fixed, cut.
- leanness 5 (D6 rationale narrates the experiment): fixed, compressed to the four observed requirements.
- leanness 6 (Constraints restate PATTERN entries): fixed, kept the four that say how the design meets an entry.
- leanness 7 (D16 repeats Scope's Out): fixed, cut.
- leanness 8 (garbled Q11): fixed.
- interactions F1, bound-breaker 2 and 3 (fresh machine cannot offer; wrong pin condition): fixed in D13; an offer may carry no key, and only a machine trusting no key pins.
- interactions F2, bound-breaker 6 (`peer start` under a strand flips serving): fixed in D11; it never changes a recorded mode or `serve off`.
- interactions F3 (moved tests need a job without `gaterun`): fixed in D3 with a stand-in held by a contract test, and a PATTERN-test-stand-ins change.
- interactions F4 (tailnet addresses read once at boot): fixed in D12; re-read each minute and after a failed read.
- interactions F5, bound-breaker 4 (helpers under sshd): fixed in D6 with root-owned wrapper scripts that set the helper role.
- interactions F6, bound-breaker 12 (route test's allowed list): fixed in D2.
- existing-paths 1 (revoked ports wait on the setup revision): fixed in D8; a revoke frees its ports at once.
- existing-paths 2, walkthrough 5, bound-breaker 10 (pool fixed at start; no home for the server's pool): fixed in D14, D2 and D4.
- existing-paths 3 (hub side still writes the Windows script): fixed in D9.
- existing-paths 4 (old script removes the new task): fixed in D9 and D10 by new script and task names.
- existing-paths 5 (two starters of the own-user server): fixed in D10; the unit is the one starter.
- existing-paths 6 (root-owned policy directory on existing machines): fixed in D8; the refused write names the root step.
- walkthrough 1 (discovery cannot run in a WSL farm): fixed in D12 and D10; the distribution only answers through a proxied discovery port.
- walkthrough 2 (keys command locks out an old farm `lym`): fixed in D9; the script installs and checks the farm user's `lym` before the drop-in.
- walkthrough 3 (port proxy stale after reboot): fixed in D10; the logon task repoints it with highest privileges.
- walkthrough 4 (which hubs an offer carries): fixed in D3 and D12 with the hub facts reader.
- walkthrough 6 (`peer start` makes keys with no peer; probes' user): fixed in D11.
- walkthrough 7 (two package channels): fixed in D9; approval carries packages, the `packages` word only reports a lack.
- bound-breaker 1 (keys command for other accounts): fixed in D8 with `Match User` and a wrapper check.
- bound-breaker 5 (sshd test skipped on the farm): fixed in D6 with a skip reason the farm reruns on the hub.
- bound-breaker 7 (units outside memory caps): fixed in D10 with a stated bound.
- bound-breaker 8 (move table and machine layers): fixed in D14 and its criterion.
- bound-breaker 9 (`\\wsl.localhost` unpinned): fixed in D9 with Microsoft's WSL documentation, and `lym peer start` prints the script too.
- bound-breaker 11 (logon task runs the operator's `lym` as root): fixed in D10; the task runs nothing in the distribution as root.
- bound-breaker 13 (pending keys outlive expiry): fixed in D12.
- bound-breaker 14 (pending offer under an approved name): fixed in D12.
- bound-breaker 15 (shared nodes): fixed in D12; dials only peers of the same tailnet user, and the WSL bound is stated.
- bound-breaker 16 (production import of the module's test support): fixed in D5 and its criterion.

## Rejected alternatives

- A nested module at `github.com/Knatte18/loomyard/lymnet`: Go's internal rule would let it import lym's `internal/`, so the compiler would not hold the boundary.
- A committed `go.work`: it gives the module lym's public packages without a require and changes how `./...` and `-mod` behave for every go command.
- Moving lym's base packages (`state`, `lock`, `lymtemp`, `logger`) into the module: lym's base would become part of its network module.
- A job interface that also carries config reads and language rows as calls: data handed at start is smaller and keeps `configengine` and `langtable` the sole readers.
- Building `lym` in the module's tests: a separate module cannot build `./cmd/lym`; re-executing the test binary reaches the same entry points.
- A container runtime for sshd: none is installed, and the repository has no precedent; namespaces are its practice.
- Keeping `authorized_keys` written by a root script after each approval: every new peer would stay a root step.
- Running the farm user's `lym` as root in the root step: root in the distribution reaches the Windows host's files.
- Discovery through the orchs alone: a machine that only serves runs no orch.
- mDNS on the LAN: it reaches every machine on a guest network; the tailnet is the operator's own.
- A pool sized by the hub's `gate.farm.slots`: it is the second count that capped the farm below the approval.
- A Windows task at boot with a stored password: it stores the operator's credentials for a convenience.
- A rendezvous server: more to run and more to attack, and two of the entry's three ways already exist.
- A root-owned keys wrapper that rebuilds each printed line: it needs a JSON reader in a root-owned script,
  and the farm user can already replace its own `.ssh`.
- A short pairing code with a commit-and-reveal exchange: the token flow has no exchange to commit in.
- Pending offers keyed by source address: a WSL farm sees every connection from its Windows host's address.
- Registering the logon task with `schtasks /create`: its documentation says it prompts for a password unless given one.

## Review rounds

### Round 1

The review's design and consistency findings are fixed in the decision record; its two parent questions, F14 and F15, stay with the parent.
`reviews/discussion/round-1-fixer-report.md` holds each finding's disposition.

### Round 2

Every finding is fixed in the decision record; `reviews/discussion/round-2-fixer-report.md` holds each disposition.
The tagged-node facts come from Tailscale's source at v1.106.4 (`ipn/ipnstate/ipnstate.go`, `tailcfg/tailcfg.go`), read on GitHub;
the restart settings from systemd.service(5) of systemd 259 on this machine.
The added entries for F14 and F15 are now applied to Scope and Open risks.

### Round 3

Both findings are fixed in the decision record; `reviews/discussion/round-3-fixer-report.md` holds each disposition.
D3 adds named language fact sets as a third stand-in and keeps the release tests that probe in lym;
D8 treats a replaced key as a revoke, read against `Approve` and `pinHubs` in `internal/peerengine/record.go`.

## Question ledger

- Q1 (resolved, parent): what part 1's module holds. The parent's decision makes it lym's network module, with the farm as one consumer.
- Q2 (resolved, auto-pick): module path and place. `github.com/Knatte18/lymnet` at `lymnet/`, required with `replace`; the Go evidence decides it.
- Q3 (resolved, auto-pick): farm server and sandbox inside or beside. Inside the same Go module as a farm layer the network layer never imports; one module keeps one boundary and one test suite.
- Q4 (resolved, auto-pick): how the module gets lym's base concerns. One counterpart owner per concern inside the module, stated by one new PATTERN entry.
- Q5 (resolved, auto-pick): what "a real sshd in a container" means. An unprivileged namespace container, per the experiment.
- Q6 (resolved, auto-pick): how a new peer needs no root. sshd's `AuthorizedKeysCommand` with an operator-owned policy directory.
- Q7 (resolved, auto-pick): how a machine finds its peers. A peer service on the tailnet, since a serve-only machine has no orch.
- Q8 (resolved, auto-pick): what the one yes covers. The pairing code, the hubs, the slot cap, each hub's packages and, when none is pinned, the release key.
- Q9 (resolved, auto-pick): which slot count wins. The approval's cap alone; the pool is the sum of caps; `gate.farm.slots` leaves.
- Q10 (resolved, auto-pick): restart after a reboot. A Windows logon task and a systemd user unit with lingering.
- Q11 (resolved, auto-pick): rendezvous server. Not built; D17 states it, and the rejected alternatives give why.
- Q12 (resolved, arbiter): whether creel's machine mail moves onto peer links in this task. It does not; the added entry for F14 keeps it on its Slack relay as a later consumer.
