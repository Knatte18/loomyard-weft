```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker list. Each claim attacked, held or broken:

1. D8: "The farm user cannot write the policy", and "A compromised farm user can admit a key to its own account alone, which it already holds". **Broken.** The keys command runs the farm user's own `lym`, a binary the farm user writes. A compromised farm user can therefore print lines without `restrict` or the forced command.
2. D8: "A write refused there, as on a machine whose policy directory an older root step made root-owned". **Broken.** No root step ever made it root-owned.
3. D8: "A revoke frees its peer's pinned ports at once … the setup revision no longer gates it". **Broken** on a machine whose root step is older than D8.
4. D8: the policy as the source of key lines readable by the farm user. **Broken.** Today's policy carries no keys.
5. D8 / D9: "A root step never executes a file the farm user can write", together with the keys command. **Broken by omission.** `AuthorizedKeysCommandUser` is unnamed.
6. D11: "it opens no port off the tailnet", and D12: "Only tailnet members reach the service". **Broken** by D10's port proxy on the host's LAN addresses.
7. D12: "dials … peers of the same tailnet user" and "only they learn a machine's hub origins". **Broken.** The listening side does not filter by user.
8. D13: the pairing code as the MITM guard ("short code"). **Broken.** The code length is unstated, the machine name is self-claimed, and two pending offers can carry one name.
9. D12: pending offers capped at a named count, dropping the oldest. **Weakened.** An offer flood evicts the genuine offer.
10. D11: "Under a strand it only starts what the operator's record already allows". **Broken** on the first run.
11. D13: "An offer whose release key differs from the key this machine trusts is refused as today". **Gap.** It says nothing on an offer that carries no key, sent to a machine that has one.
12. D13 / D16: the first yes pins the trust root, and D16 installs only against the trusted key. **Held.** The pairing code covers both release keys, and `lymrelease.Trusted` (`internal/lymrelease/trust.go:16-37`) matches "neither pin nor own key".
13. D14 bound: a sum above threads is named, never refused. **Held.**
14. D9 bound: a package added after approval waits for the next root step. **Held.** The parent's question is in Open risks.
15. D6 skip bound. **Held.**
16. D1: "nothing in lym builds or installs it that way". **Held.** Not refuted from context.

Findings:

- **BLOCKING · design · `_lym/discussion/decision-record.md` D8 Bound**
  - Summary: D8 says a compromised farm user can only admit a key "to its own account alone, which it already holds". This understates the new edge.
    - sshd runs the farm user's `lym` as the keys command. The peer setup script installs that binary as the farm user, into the farm user's own install directory (`internal/peerengine/setup.go`: `installServerScript` runs under `runuser -u lymfarm` and `mv`s into `FarmInstallDir`).
    - So a farm user that escapes a run can replace that binary and print key lines without `restrict`, `permitlisten` or the forced command.
    - That gives an outside key an unrestricted, persistent shell and arbitrary TCP forwarding from the farm machine onto the LAN and tailnet.
    - Today the root-owned `authorized_keys` fixes those options, and D8 removes that guard with no bound for it.
  - Fix: state the bound. Options:
    - the root-owned wrapper forces the options itself, discarding everything but the key, with the wrapper adding `restrict`, the ports and the forced command;
    - the keys command runs a root-owned binary the farm user cannot write.
    Also name `AuthorizedKeysCommandUser`.
  - Evidence: `internal/peerengine/setup.go:180-207,271`; record D8 lines 172-187.

- **BLOCKING · design · D10 and D11 Bound / D12 Bound**
  - Summary: D10 points the discovery port "on the host's addresses as today and its tailnet address". The Windows port proxy and firewall rule therefore expose the peer service on the host's LAN addresses.
    - That breaks D11's "opens no port off the tailnet" and D12's "Only tailnet members reach the service, and only they learn a machine's hub origins".
    - Any LAN host, such as a guest network, can then send offers and read hub origins.
  - Fix: proxy the discovery port on the tailnet address alone, or state the LAN exposure as the bound and what it lets through.
  - Evidence: record lines 216-218, 243, 263-264.

- **MEDIUM · design · D12 Bound**
  - Summary: only dialling is limited to peers of the same tailnet user. The listening side accepts any tailnet member, such as a node shared in from another account (`Peer[].UserID` differs).
    - Such a node gets the hub origins and leaves pending offers, contrary to the stated bound that only "tailnet members" learn origins under the same-user intent.
  - Fix: the listener also checks that the source address belongs to a `tailscale status` peer of the same user, or the bound names shared nodes.
  - Evidence: record lines 251, 263; `tailscale status --json` on 1.106.4 shows `UserID` per peer.

- **MEDIUM · design · D13 / D12**
  - Summary: the pairing code is "short", with no length or derivation stated, and an offer's machine name is self-claimed.
    - A tailnet member can offer itself under the name of the machine being joined.
    - It can grind its own key until code(this machine, attacker) equals the code the genuine pair shows, since both genuine offers are public to any tailnet member.
    - Nothing states which offer `lym peer approve &lt;machine&gt;` takes when two pending offers share an unapproved name.
  - Fix: state the code's entropy, or a derivation that grinding cannot match, such as a commitment before the exchange. Refuse `approve &lt;machine&gt;` while two pending offers carry that name.
  - Evidence: record lines 255-262, 273-277.

- **MEDIUM · design · D8 (older root step)**
  - Summary: "A revoke frees its peer's pinned ports at once; the setup revision no longer gates it" fails on a machine whose drop-in predates D8.
    - There the root-owned `authorized_keys` still holds the revoked peer's line with its `permitlisten` ports until the root step reruns.
    - Today `dropAppliedRevokes` keeps a revoke's ports reserved until the applied revision reaches it. D8 drops that guard, so a newly approved peer can be pinned to ports the revoked key still forwards.
  - Fix: keep a revoke's ports reserved while the applied revision is below D8's, or state that bound.
  - Evidence: `internal/peerengine/setup.go:79-99`; `internal/peercli/verbs.go:239`; record line 180.

- **MEDIUM · design · D8**
  - Summary: D8 has the keys command print a key line "for each peer the policy approves", but today's policy holds no keys.
    - `PolicyPeer` carries only name, hubs and slots. The keys live in the record and the operator's peers directory, which the farm user cannot read.
    - The record does not say that the policy gains the peers' public keys or how the farm user reads them.
  - Fix: state that the policy carries each approved peer's public key, as the single source the keys command reads.
  - Evidence: `internal/peerengine/policy.go:33-50`.

- **LOW · consistency · D8**
  - Summary: "a machine whose policy directory an older root step made root-owned" has no basis.
    - The peer setup script has created the policy directory owned by the operator (`install -d -m 0755 -o &lt;uid&gt; -g &lt;gid&gt;`) since it was introduced in 9ef51765f.
  - Fix: drop the clause, or name the version that did so.
  - Evidence: `internal/peerengine/setup.go:270`; `git log -S` names 9ef51765f.

- **LOW · design · D11 Bound**
  - Summary: "Under a strand it only starts what the operator's record already allows" fails on the first run.
    - With no record, `lym peer start` under a strand records the serving mode, writes and enables units, enables lingering and starts the peer service.
    - The peer service then answers tailnet members with hub origins, all on an orch's (possibly injected) request.
  - Fix: either refuse the first run under a strand, or state that the first run under a strand may start the peer service and what that exposes.
  - Evidence: record lines 236-244.

- **LOW · design · D12 Bound**
  - Summary: a cap that drops the oldest pending offer lets any tailnet member flood offers and evict the genuine one before the operator approves it. Each flooded offer also mints a key.
  - Fix: cap per source address or per name, or state the eviction as the bound.
  - Evidence: record lines 257, 262.

- **LOW · design · D13 Bound**
  - Summary: an offer with no release key may now be sent. D13 refuses an offer whose key "differs from the key this machine trusts", but does not say whether an offer with no key is refused or approved on a machine that trusts a key.
  - Fix: state it.
  - Evidence: record lines 278, 285.

Tool calls:
1. `git log -S` on `internal/peerengine/setup.go`, plus `internal/peerengine/policy.go` lines 1-60 and `internal/peercli/verbs.go` lines 220-250. The context lacked the policy file's shape, the revoke path's note and when the policy directory's ownership was set.

No throwaway repositories created.
