---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The bound is accepted, which the fix key offers as one choice. The criterion then checks that the command runs as the farm user and that each printed line carries restrict, the ports and the forced command. The proposed check, that a printed line without restrict is refused or rewritten, fits only the other choice, a root-owned wrapper that rebuilds lines."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposal stops the setup revision rising for a destination change. sshdDropInText in internal/peerengine/setup.go writes the port into the root-owned drop-in, so a changed SSH port does need a root step. D9 therefore reruns the scripts for a changed port, outside the revision, and a changed host asks for none. D9 also records the revision under a new file name, since the old applied file holds a count of policy changes. D8 says who writes the policy once the script no longer does."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Pending offers are keyed by machine name and public key, not by source address. docs/gate-farm.md says the port proxy hands sshd every connection from the Windows host's own address, so on a WSL farm every offer has one source and an impostor under a genuine name would replace the genuine offer. The per-address cap holds off WSL, and the WSL flood bound is stated. The collision refusal, the cap and age values and the code's length and derivation are in place."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The second alternative is taken: no mode is recorded until the farm user exists. The Windows script's last step then runs lym peer start again, so the operator still takes one start step."
  - id: F11
    disposition: fixed-differently
    reason: "The restart policies are named, but no replacing server after a drain is, since an own-user server never drains for another. serveHeld in internal/farmserve/serve.go returns ErrRunning for an own-user start that finds the lock held, before handOff, and only a handed pairing drains a server. D10 states the restart by process replacement instead, and how the unit takes over from a server started outside it."
  - id: F12
    disposition: fixed-differently
    reason: "Microsoft's schtasks create page does not support the proposed claim: it says schtasks always prompts for a password unless given one. D10 registers the task through Register-ScheduledTask with an interactive principal, and marks the promptless elevation as inferred and left to the live trial. The changing NAT address is cited from Comparing WSL Versions, since the networking page does not state it. No page read states that portproxy needs elevation, so D10 says only that today's script runs it elevated."
  - id: F13
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "The first alternative is taken, but on go.mod instead of go.sum: the module requires the versions lym's go.mod requires, with a tier0 check. go.mod names the required versions, while go.sum also holds hashes of versions no build selects."
  - id: F18
    disposition: fixed-differently
    reason: "The proposed text says releases travel once one side holds a release key. lymrelease installs only a release that verifies against a key the receiver trusts, so both sides must trust one key. D13 says that and names lym machine release trust or a new approval as the way there."
---

# Round 1 fixer report

All changes are in `_lym/discussion/decision-record.md`, with a round entry and rejected alternatives in `_lym/discussion/support-log.md`.
`lym loom validate-discussion` answered `ok: true` after the self-check's edits; one sentence of D12's rationale was reworded after it.
No code or test changed, so no test was red-checked and no gate run was needed.

## Changes

- **F1**: D4 lists the test counterparts, D7 names the scans and the gate's tier choice that apply them,
  `PATTERN-test-isolation` and `PATTERN-test-speed` each have a `changes` bullet within the cap, and a `tier0` criterion covers the scans.
- **F2**: D12 says what destination an offer names.
  A WSL farm leaves its host out and the dialling machine fills in the address it dialled.
  D11 records the SSH port and writes the peer setup script from it, with criteria under D11 and D12.
- **F3**: D8 names the farm user as `AuthorizedKeysCommandUser` and states the wider bound; the Constraints line says never as root.
- **F4**: D8 keeps ports parked until the root step with the drop-in has run; the D8 criterion covers it.
- **F5**: D8 adds the public key to each policy peer and names the policy as the login allow-list.
  D9 says when the revision rises, and that the script carries neither policy nor key.
- **F6**: D10 proxies the discovery port on the host's tailnet address alone, D12 answers only peers of its own `UserID`,
  and the WSL bound is stated. The D12 bind criterion refuses another user's address.
- **F7**: D12 holds the caps and the age, D13 the collision refusal and the pairing code's 130 bits and derivation.
  The code covers the release key both trust once approved, so the first yes does not change the code the second machine shows.
- **F8**: D12 marks a key discovery made, and expiry removes only a marked key.
- **F9**: D11's bound lists what a first run under a strand may do; D15 starts the service only where a `lym peer start` started it before.
- **F10**: D11 states the WSL exception, with a criterion.
- **F11**: D10 names each unit's restart policy, with a criterion.
- **F12**: D10 and D12 name their sources, the tool versions observed here, and what stays inferred.
- **F13**: the `PATTERN-test-stand-ins` bullet and D3's rationale name the job stand-in as the one exception.
- **F16**: D8 names the machine whose root step never ran.
- **F17**: D4, D7's rationale and a new criterion agree on one set of versions.
- **F18**: D13's bound covers an offer with no release key and the case where neither side trusts one.

## Self-check

Every fork returned a report.

- fix-consistency 1, MEDIUM (a fresh WSL run records port 22): fixed in D11 and its criterion.
- fix-consistency 2, MEDIUM ("has run" after a run that starts nothing): fixed in D11 and D15.
- fix-consistency 3, LOW (a changed port concerns both scripts): fixed in D9.
- fix-consistency 4, LOW (`--ssh-port` beside a recorded port): fixed in D11.
- fix-consistency 5, LOW (no criterion for the Windows script's last step): fixed.
- fix-consistency 6, LOW (the live trial's check missing under Open risks): fixed.
- fix-consistency 7, LOW (the peer service's glossary line): fixed in D18.
- fix-claims 1, MEDIUM (an own-user server never drains): fixed in D10; the drain criterion is replaced.
- fix-claims 2, MEDIUM (a live session keeps a freed port): fixed in D8 with a policy recheck in `forward`, and in its criterion.
- fix-claims 3, LOW (the already-running exit status): fixed in D10.
- fix-claims 4, LOW ("alone" never established): fixed in D10's rationale.
- fix-proposal 1, MEDIUM (an evicted offer loses a key the other side approved): fixed in D12; eviction keeps the key.
- fix-proposal 2, MEDIUM (a server started outside the unit): fixed in D10, with a criterion.
- fix-proposal 3, LOW (tagged machines share a user): fixed in D12, marked there as assumed.
- fix-proposal 4, LOW (a WSL machine that only sends is sent to the farm setup):
  fixed in D11, which names own-user mode and the token flow for it.
- fix-proposal 5, LOW ("has run" is ambiguous): fixed with fix-consistency 2.
- fix-way-forward 1, MEDIUM (the WSL first run's port): fixed with fix-consistency 1.
- fix-way-forward 2, MEDIUM (a token with no destination): fixed in D12 and D13.
- fix-way-forward 3, MEDIUM (the named script may be missing or stale):
  fixed in D8, D9 and the criterion, which name `lym peer start`.
- fix-way-forward 4, LOW (an endless retry off a tailnet): fixed in D10.

## Disputed

## Deferred

## Rulings
