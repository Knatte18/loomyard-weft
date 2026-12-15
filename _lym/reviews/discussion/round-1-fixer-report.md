---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed example, mapping the operator's uid to an unmapped id, leaves the kernel's access check on the operator's real id, so owner bits still apply; a mask set misses any mount it does not list. Each own-user runner instead runs as a subordinate id from the operator's /etc/subuid and /etc/subgid ranges, mapped through newuidmap and newgidmap, with no supplementary group; the Windows-drive and interop probes are kept by name and D6's Bound names what stays readable."
  - id: F4
    disposition: fixed-differently
    reason: "No new directory: the own-user server mounts a tmpfs over /srv in its own mount namespace, which needs no write right on /srv, and makes the RAM root at lymdirs.FarmRAMRootDir inside it, so the existing lymdirs name, its short socket-safe path, and a place outside every runner mask all hold."
  - id: F5
    disposition: fixed-differently
    reason: "D1 now has the sender's revoke remove the relay line. The criterion pins that the revoke removes the line from authorized_keys rather than that sshd takes no session: the repository has no sshd fixture (internal/testkit/farmkit holds farmkit.go and probes.go only), and sshd's refusal of a removed key is sshd's own contract."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "D5's Bound cites sshd(8), AUTHORIZED_KEYS FILE FORMAT, and names SSH_ORIGINAL_COMMAND as the fix asks; the pty and forward denial rests on that citation alone, the fix's second option, since no sshd test fixture exists to run such a row."
  - id: F13
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "The premise that the listener's install holds only an in-process mutex is false: lymrelease.Install takes the machine-wide file lock lymdirs.ReleaseInstallLockName (internal/lymrelease/install.go:53), and the listener installs through it (internal/farmlisten/release.go:202). D6 now names that existing lock instead of marking a new one, and states that an own-user server's Hello says it takes releases, so the listener sends no bare binary, and that an Update frame reaching it is refused with its down cause."
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Round 1 fixer-report — discussion

F14 is `decision`-class and went to the parent; no ruling on it reached this round.

## Changes

Every change is in `_lym/discussion/decision-record.md` unless named otherwise.

- F1: D5 gives each farm-user peer key a forced command `lym farm entry <peer>`, written by a peer setup script on the serving machine. That entry refuses a peer the policy file does not approve, and the server takes a new `lym` only as a signed release.
  D6 keeps each peer's pairings, trees and stores in that peer's own directories. D1's revoke text and its Bound now say a revoked peer reaches only the refusing forced command. D4's Bound names the forced command.
- F2: D3's carry-over is now a one-time approval on both sides. Until both machines approve, the hub runs on its own machine and the way forward is named. D4 has a pairing carry the hub's origin, which the server matches.
  The D1/D3/D4 criterion pins the local run before approval, the farm run after it, and the return to local after a revoke. The Goal and PATTERN text needed no change, since both hold again.
- F3: fixed differently (see frontmatter). D6 runs own-user runners as subordinate ids and rewrites the Bound. Auto-mode assumptions and PATTERN changes follow.
- F4: fixed differently. The own-user RAM root is a tmpfs over `/srv` in the server's own namespace, at `lymdirs.FarmRAMRootDir`.
- F5: fixed differently. D1 now says revoke on a sender removes the relay line. The D5 criterion pins that the line is removed.
- F6: D2's token carries the serving mode. D5 says a later `serve on --own-user` requires a new offer on each sender, whose `approve` replaces the peer's entry, and the runner's down cause names the same.
- F7: D5's relay refuses a hub whose switch is off, a hub that does not list the peer, and a peer the sender's record does not approve. The per-hub record check is gone.
- F8: D5's runner holds one session per sender hub. It learns those hubs from a `hubs` session and asks again at each redial and at least once a minute.
- F9: D5's peer setup script on the serving machine authorizes every approved peer key and owns the farm user's `authorized_keys`. `approve` and `revoke` name its run as the way forward. D4 says serving starts once that script has run.
  A sender's setup script keeps its packages and authorizes no key. The plan notes point at the setup script's code.
- F10: D1's granting verbs refuse inside a tent, and also under `LYM_STRAND_NAME`, naming the way forward. The shell guard also denies them. The orch keeps the verbs that grant nothing. D1's Bound names the gap left on an untented machine.
- F11: D7's kept-off run waits for a slot, or for an expected peer within `FirstDialGrace` or `RedialGrace`. It fails only when no listed peer is connected or expected.
- F12: fixed differently. D5's Bound cites sshd(8) and names `SSH_ORIGINAL_COMMAND`.
- F13: D5's `lym peer link` refuses inside a tent and refuses unless sshd started it. It names what a local caller could already read.
- F15: D6's start probe is the real runner-namespace start, and its refusal names both sysctls, the subordinate ranges and the uidmap helpers.
- F16: D4 says the policy directory and file belong to the operator's user, and the farm user may read them but not write them.
- F17: fixed differently. D6 names the existing install lock and the handling of the Update frame.
- F18: D9 says the operator's `lym` on a farm-user machine takes releases over its own hubs' links. With no such hub, the operator installs it by hand.
- F19: deleted D6's Rationale second sentence and the D5 Rationale clause on the stdio relay. D6 line 116 is unchanged.
- `_lym/discussion/support-log.md`: a Round 1 entry, rejected alternatives for the per-peer farm user, the implicit carry-over, a mask set and a sysctl probe, and amended ledger entries Q3, Q4 and Q10.

- Gate finding `pattern-change-over-cap`: the round's additions pushed the `PATTERN-gate-farm` rule text in `## PATTERN changes` to 372 characters, over the 280 cap.
  It now reads at 279 characters, with the same rules in shorter words: the forced-command logins, the masked home and own-user subordinate ids stay; the detail lives in D5 and D6.

No test was added or changed, so nothing was red-checked; the artifact is a decision record.

## Self-check

- fix-consistency 1, LOW, D6 criterion stale: fixed. It now pins a 0600 operator file outside home and the refusal without a subordinate range.
- fix-consistency 2, LOW, Open risks missing the subordinate-range dependency: fixed with a new Open risks line, leaving F14's line to the parent.
- fix-consistency 3, LOW, D4's serving start ignoring the script run: fixed.
- fix-consistency 4, LOW, `lym farm entry` missing from Constraints and D10: fixed in `PATTERN-cli-cobra`, D10 and its Review criterion.
- fix-consistency 5, LOW, listing skipping the approval check: fixed.
- fix-claims 1, MEDIUM, `port-forwarding` not limited to the transport: fixed. The peer setup script sets `AllowTcpForwarding remote`, and the Bound says a login keeps only the remote forward.
- fix-claims 2, LOW, D7 naming only `FirstDialGrace`: fixed, now names `RedialGrace` as well.
- fix-claims 3, LOW, "single key" in the plan notes: fixed to the record's keys and packages.
- fix-proposal 1, MEDIUM, Septim cannot approve without an operator `lym`: fixed. D3's way forward names installing the operator's `lym` on Septim and trusting the release key.
- fix-proposal 2, MEDIUM, the listing session has no `SSH_ORIGINAL_COMMAND`: fixed. The listing is a `hubs` command.
- fix-proposal 3, MEDIUM, packages lost with the moved setup script: fixed. The sender's script keeps the packages, and the serving machine's peer setup script owns only the keys, the sshd forwarding setting, the policy directory and the first install.
- fix-proposal 4, LOW, merged with fix-way-forward 3, strand refusal naming no way forward: fixed.
- fix-way-forward 1, MEDIUM, sshd criterion rows lacking a fixture: fixed. The rows pin the line removal and leave the pty and forward denial to the citation, which changes F5 and F12 to fixed-differently.
- fix-way-forward 2, MEDIUM, probe refusal missing the uidmap helpers, with an unstated root step: fixed. D6 names the helpers and the root step, and Open risks names the gap.
- fix-way-forward 4, LOW, `approve` replacing an existing entry: fixed in D5's way forward.

## Disputed

None.

## Deferred

None.

## Rulings

None.
