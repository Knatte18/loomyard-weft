---
verdict: BLOCKING
findings:
  - id: F4
    severity: BLOCKING
    class: consistency
    location: _lym/discussion/decision-record.md:97
    summary: "D3 says every later connection proves the recorded key, and the declared PATTERN-peer-join text says the same (decision-record.md:620), while D3's own Bound and D15 keep a connection with no proof that carries releases."
    fix: "Make the three places state the exception D15 and D3's Bound already hold. (1) In D3, line 97, write: Every later connection proves the recorded key, except one that carries signed releases alone (D15). (2) In D6, line 200, write: Each connection opens with the key proof, bar D15's release-only link, and then says what it is. (3) In `## PATTERN changes`, line 620, replace the text of the `PATTERN-peer-join` bullet with: Joining a peer: only the operator's `lym peer join` at a terminal, with a role; keys only from their untagged tailnet nodes, SSH or an old approval, proven on every connection but a release-only one; release key pinned only in a join; farm keys only via `AuthorizedKeysCommand`. (test) The words 'old approval' cover the keys D3 and D15 keep from today's approvals, among them those taken from a pasted offer token, which come from neither a tailnet node nor an SSH login. The rule text above is 278 characters, under the cap of 280 (`MaxEntryTextChars` in internal/pattern/check.go)."
prior:
  - id: F1
    status: resolved
    answer: "D3 now has both sides sign both fresh shares, the names, the public keys and the dialling side, and encrypts every frame after the proofs, so a relay holds no key and cannot substitute a share."
  - id: F2
    status: resolved
    answer: "D15 adds the start of a farm listener and of an own-user farm server as restarters. lymnet/farmserve/modesownuser.go replaces the server's first process with the installed lym before it enters its namespaces again, and internal/gatecli, which starts the listener, may import the unit code."
  - id: F3
    status: resolved
    answer: "D7 keeps a release only when the installed lym hashes to its manifest and the farm user's server reported running it, and the signing machine's deploy takes the copy before it puts the new lym in place."
---

# Discussion review, round 3

### [BLOCKING] The declared peer-join rule forbids the release-only link D15 needs

**Location:** `_lym/discussion/decision-record.md:97`

**Issue:** D3 opens with "Every later connection proves the recorded key."
The declared `PATTERN-peer-join` text requires a key "proven by every connection",
and that listed text is what the landed diff is judged by.
D15 keeps a link to a build that knows no key proof, which carries releases.
D3's Bound now adds that a relaying process can strip the proof and leave the same link between two new builds.
So the code D15 asks for violates the declared entry.
A plan writer who follows the entry refuses the proofless link,
and no link then carries the new release to a machine still on today's build.

## The focus questions

- **D3 key proof:** a process that relays between two known peers cannot count as either of them,
  and cannot read or change what follows the proof.
  Both sides sign both fresh X25519 shares, so the relay cannot put its own share in,
  and the dialling side in the signed text stops it from dialling both and joining the two halves.
  D3's Bound, D6's Rationale, the first Constraint and D15's added fields agree with that.
  D3's first sentence and D6's "each connection opens with the key proof" leave out the release-only link (F4).
  The D3, D4 acceptance bullet covers a changed frame and a reused proof, and neither reading nor a farm connection.
- **D15 upgrade:** the peer service restarts itself after its own install,
  and the other places are a farm listener's start, an own-user server's first process, the deploy, a join and an admit.
  Each can restart the unit: the own-user first process runs outside its namespaces,
  and the listener's start is in `lym`, above the `lymnet` layering.
  A service outside its unit is reported in its start's output or log and by `lym peer list`.
  A failed restart of a service inside its unit has no stated report.
- **D7 swap back:** after a failed release gate the failing deploy has already copied the release that served,
  and later deploys find an unsigned `lym` and keep that copy.
  After two installs before the server took the first, the second finds a release the server never reported,
  so the earlier copy stays.
  The one copy the login would refuse is one signed by a key the machine has since replaced.

## Rejected

An incremental round takes a new finding only at BLOCKING.
These are real gaps below that bar, listed for the writer and not as findings.

- A WSL distribution on the new build and an old build that dials it through the port proxy:
  D4 serves no unproven caller, while D15 gives such a build a release link.
  The distribution can dial the old build once the Windows script has run again.
- D15 does not say that a release-only link never displaces a proven one,
  or that a peer which once proved its key is still taken without proof. It carries signed releases alone.
- The D3, D4 acceptance bullet has no check that the relay reads no frame, on the link or on a farm connection,
  so a build that authenticates without encrypting passes it.
- D15 names where an out-of-unit service is reported, and not where a failed `systemctl --user` restart is.
- After a release key is replaced, D7's kept copy can carry the old key's signature, which the rewritten login refuses.
  It takes the operator's own change of trust and a root step.
- The declared `PATTERN-gate-farm` text drops the current entry's forced-command logins, masked home and subordinate ids,
  though the Scope leaves confinement unchanged.
  The entry's background and its tests still hold them.
