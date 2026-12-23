---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Made the proposed restart in D7 and D15, and widened it: `lym peer join` and the far side's `lym peer admit` also restart a peer service of today's build, since a hand install on an SSH-only pair involves no deploy. A service outside its systemd unit is not restarted, and the text names the way forward."
  - id: F3
    disposition: fixed-differently
    reason: "Kept the proposed copy, but not the peer setup script as the way forward at the first upgrade: lymnet/peerengine/setup.go:373 pipes the operator's installed lym to the farm user, which is the build that failed. The way forward is to mend the cause on the machine or deploy a newer release. A refused release is never kept as the copy, and the deploy keeps the copy on the signing machine, where no install runs."
  - id: F4
    disposition: fixed-differently
    reason: "Made the proposed refusal, and added that `lym peer start` lifts it once a cause on the machine is mended. Without that, a full disk would keep a good release out until another deploy."
  - id: F5
    disposition: fixed-differently
    reason: "Made the proposed condition, and also excluded a server that refused the release and a running server of today's build. lymnet/farmserve/serve.go:270 shows that a swapped server falls back by itself, and `release-install` would put the refused release over it."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Took the second of the two proposed choices: today's peers keep their keys in the policy until the farm user's server runs the new build. Dropping them at once ends today's forward sessions, lymnet/farmserve/entry.go:107, and cuts active runs."
  - id: F8
    disposition: fixed-differently
    reason: "Made the proposed change, but the cap drops only keys no connection has proved, and D3 lets a new answer replace only such a key. Otherwise a caller that recorded an evicted key could never take the new one under F1's rule."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Made the separate task, but each run hands the status over once and ends, so the unverified behaviour of a second start of a running task does not matter."
  - id: F11
    disposition: fixed-differently
    reason: "Made the proposed script, and kept the step that points the discovery port at WSL at every logon, since WSL's address changes."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "Made the proposed write, and marked the written role as derived until the first join, since D15's other rules need to tell it from a joined role. The text also says when `lym peer join --send` is needed later."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "Made the proposed change, and added what a machine linked over SSH sees, since F19 removes its key line and it can then prove no key."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "Made the proposed change, but the text does not say that the approval gives the stamp: internal/creelengine/machineinbound.go:141 stamps by the sender's role, and `lym approve` decides only delivery."
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed-differently
    reason: "Made the proposed change, and added `--trust-orch none`, what a machine left with neither half does, and that `forget` and `block` say what they drop."
  - id: F21
    disposition: fixed-differently
    reason: "The new server removes the stored pairings only once it serves, not at its start, so a server that fails its start probes leaves them to the build it falls back to."
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed-differently
    reason: "Stated the case in D13 and in the Review bullet as an assumption that was not tried. No kernel documentation was read, so none is cited."
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed-differently
    reason: "Kept the farm-key rule in shorter words: the proposed text counts 287 characters, over the 280 cap in internal/discussionparser/patternchanges.go:169. The new text counts 278."
---

# Fixer report, discussion round 1

## Changes

All changes are in `_lym/discussion/decision-record.md`, but one line in `_lym/discussion/support-log.md`.
`lym loom validate-discussion` passed after the last edit.
No test, build or gate was run, since the round changes no code.

- **F1:** D3's rules on a new key and a new name, its Rationale and Bound, the first Open risk and the D3, D4 criterion.
- **F2** (fixed differently): D7's restart rule, D15's restart of today's peer service, and a D15 Review bullet.
- **F3, F4, F5** (fixed differently): D7's fallback install and swap back, the D7 criterion, and the `lym peer start` row in D14.
- **F6:** D7's restart waits for active runs and closes the farm connections itself.
- **F7** (fixed differently): D7's policy paragraphs.
- **F8** (fixed differently), **F9:** D4's answer to an unproven caller, D11's first round, D3's rule on when a key is recorded.
- **F10, F11** (fixed differently): D4's feed task and the script for a send-only machine.
  The support log's auto-pick on the feed follows.
- **F12:** D5 names `lym peer admit`, its guard and its bound, and the verb table criterion has the row.
- **F13** (fixed differently), **F14:** D15's written role and the result of the first join.
- **F15** (fixed differently), **F19:** D8's word to a blocked machine and the key lines, and D3's rename rule.
- **F16:** D15's step for a farm user's server in a pair joined over SSH alone, and what happens to an own-user server.
- **F17** (fixed differently): D10's text on the Slack relay.
- **F20** (fixed differently): D1's lists and D8's last named machine.
- **F21** (fixed differently): D6's stored pairings.
- **F22:** D12's way forward names the layer.
- **F23, F24** (F24 fixed differently), **F25:** D13's probe and Bound, its Review bullet and its live-trial bullet.
- **F26** (fixed differently): the new text of `PATTERN-peer-join`.

## Self-check

All four forks returned a report. None created a throwaway repository.

- fix-consistency, MEDIUM: the far side of an SSH pair never restarts its peer service. Fixed: `lym peer admit` restarts it.
- fix-consistency, MEDIUM: keys approved today and SSH keys read as replaceable. Fixed: both count as recorded at once.
- fix-consistency, MEDIUM: a derived role cannot be told from a joined one. Fixed: the role is marked as derived.
- fix-claims, MEDIUM: D7 ignored the server's own fallback and could install a refused release over it.
  Fixed differently: such a server is left serving, and a running server of today's build is left to the share.
- fix-claims, LOW: the signing machine keeps no copy. Fixed: the deploy keeps it.
- fix-claims, LOW: `lym approve` does not give the stamp. Fixed.
- fix-proposal, MEDIUM: keys approved today can be replaced. Fixed, the same as fix-consistency's second finding.
- fix-proposal, MEDIUM: a cause on the machine keeps a good release refused. Fixed: `lym peer start` lifts the refusal.
- fix-proposal, MEDIUM: the signing machine keeps no copy. Fixed, the same as fix-claims' second finding.
- fix-proposal, LOW: "linked" could drop an offline peer's key. Fixed: a recorded peer's key never goes.
- fix-proposal, LOW: `forget` can turn a farm off unsaid. Fixed: both verbs say it and name the join.
- fix-proposal, LOW: the send half is fixed at one moment. Fixed: D15 names `lym peer join --send` for a later hub.
- fix-way-forward, MEDIUM: the far side's restart. Fixed, the same as fix-consistency's first finding.
- fix-way-forward, MEDIUM: a machine that comes back with a new key is refused. Fixed: D8's verbs keep the machine's own key.
- fix-way-forward, MEDIUM: an evicted key may already be recorded. Fixed: only unproven keys go.
- fix-way-forward, LOW: the operator cannot read the named log. Fixed: the text says it takes root.
- fix-way-forward, LOW: `forget` alone does not bring a peer back on a derived machine. Fixed: D3 names the join too.

## Disputed

## Deferred

## Handed to the parent

## Rulings
