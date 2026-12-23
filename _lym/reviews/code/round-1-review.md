---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: lymnet/peerservice/link.go:279
    summary: On an SSH link this side opened, a later word from a peer that names a login and no host is recorded with the destination host "invalid IP"
    fix: "In takeFrame pass `open.dialled && !open.ssh` as the last argument of readPeerOffer, so WithHost never runs with the zero address of an SSH link; the opening exchange already guards this with way.address.IsValid() in exchange.go. Extend the SSH subtest of TestJoinedMachinesLinkAndNoOtherDoes to assert the recorded destination after a second round (that the assertion fails on today's code is unverified)."
    origin: lens:code-correctness
  - id: F2
    severity: MEDIUM
    class: design
    location: lymnet/peerservice/sshlink.go:198
    summary: sshConn.Close kills ssh right after closing its input, so the block verdict endLink wrote into the pipe can be lost and a peer this machine logs in to is never told it is blocked
    fix: "In sshConn.Close, close c.in, then wait for c.command.Wait in a goroutine and call Process.Kill only when it has not returned within a bound such as sshReap; take the result of that one Wait and then close c.out. Closing the input must let ssh exit by itself once it has forwarded what was written. No test seam that runs a real sshConn was verified; dialSSH runs the program `ssh`."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: scope
    location: lymnet/peerservice/meeting_integration_test.go:859
    summary: The D8 acceptance criterion and card 7 ask the meeting test for a blocked machine that comes back under a new name on the same node, and the block subtest only redials under the old name
    fix: "In the subtest APeerBlockedWhileLinkedLosesTheLinkAndStaysOut, after the block, bring beta back under a new machine name on the same node id with its key, and assert that alpha adds no entry and keeps no link, and that beta records BlockedBy. That the added assertion fails once the block is broken is unverified."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmssh.go:377
    summary: The refused-login way forward tells the operator to run `lym peer join --farm`, a flag the verb does not have
    fix: "Replace `lym peer join --farm` in that message with `lym peer join --farm-for <this machine's name>` on the farm machine, saying that the names the farm covers already stay in the list since the flag replaces it, as noFarmCause in internal/peercli/list.go words it. Use whatever machine name the function or its caller has at hand; which that is was not checked."
    origin: lens:code-affected-set
  - id: F5
    severity: LOW
    class: design
    location: lymnet/peerengine/learn.go:153
    summary: renamePeerKey moves the key files before the record is written, so a failed policy or record write leaves the entry under its old name with no key, and a new one is then made and refused by the peer
    fix: "In LearnPeer and AdmitPeer keep the old name's key files until records.UpdateJSON has returned nil: create the files under the new name inside the update (copy or hard link, replacing what DiscoveryKey made there) and remove the old name's key, host key and lock only after the write. renamePeerKey in pending.go is the function to split."
    origin: lens:code-correctness
  - id: F6
    severity: LOW
    class: design
    location: lymnet/farmserve/peers.go:86
    summary: On a machine joined with --farm-for all, the blocked and uncovered refusals name an explicit --farm-for list, which would narrow the role from every sender to those names
    fix: "Add a FarmAll member to peerengine.Policy, set from Record.FarmAll in policyOf (lymnet/peerengine/policy.go), and have blockedRefusal and uncoveredRefusal in farmserve/peers.go name no --farm-for step when it is set: the block case then names `lym peer block <peer> --remove` alone."
    origin: lens:code-correctness
  - id: F7
    severity: LOW
    class: design
    location: internal/peercli/list.go:656
    summary: lym peer list calls an open link over SSH `tailnet`, and its runs possible, when the entry also holds a node id, since the kind comes from the entry and not from the open link
    fix: "Add `SSH bool` (json `ssh,omitempty`) to peerservice.Meeting, set it from peer.ssh in Discovery.link and from held.ssh in recordRefusal, show link `ssh` in runList when meeting.Linked and meeting.SSH, and have linkBar in internal/peercli/runs.go answer the one-tailnet cause for such a meeting."
    origin: lens:code-correctness
  - id: F8
    severity: LOW
    class: design
    location: lymnet/peerservice/exchange.go:434
    summary: While a WSL distribution's status feed is stale, each round sends its word with no host, so a sender it dialled records no destination and stops placing runs on it though the link stands
    fix: "Have Discovery keep this machine's host address from the last status read that gave one, apart from the status that setStatus clears on a stale feed, and have hostAddress return it, so sendRound keeps naming the destination. Admission and dialling keep using the cleared status."
    origin: handler
  - id: F9
    severity: LOW
    class: consistency
    location: pattern/PATTERN-gate-farm.md:8
    summary: "The background's Rule line now says both machines admitting the hub while the PATTERN.md entry says approving, and the decision record says the entry keeps its text in this part"
    fix: "Restore `both machines approving the hub` in the Rule line of pattern/PATTERN-gate-farm.md so it reads as the PATTERN.md entry does; the clause bullet below it may keep `admit`."
    origin: lens:code-affected-set
  - id: F10
    severity: NIT
    class: consistency
    location: docs/gate-farm.md:60
    summary: Docs and a pattern file still call what a machine says of itself an offer, which the plan's naming decision rules out
    fix: "In docs/gate-farm.md line 60 write `the SSH port the machine names to its peers` in place of `the machine's offers name`, and in pattern/PATTERN-network-module.md line 41 write `at each exchange with a peer` in place of `at each offer exchange`."
    origin: lens:code-affected-set
  - id: F11
    severity: NIT
    class: consistency
    location: cmd/lym/sandbox_coverage_test.go:68
    summary: The peer exclusion reason reads rewritethe
    fix: "Write `rewrite the` in that Why string."
    origin: lens:code-affected-set
  - id: F12
    severity: NIT
    class: consistency
    location: lymnet/peerengine/peerengine_test.go:179
    summary: Two test names still call a peer approved after approvals were removed
    fix: "Rename TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts to TestKeyLinesHoldEachLinkedPeerToItsForcedCommandAndPorts, and TestPruneRemovesThePeersThePolicyNoLongerApproves in lymnet/farmserve/ramroot_test.go to TestPruneRemovesThePeersThePolicyNoLongerCovers; grep pattern/ and docs/ for the old names and update any hit."
    origin: handler
---

The diff builds every decision of the record.
Nothing found breaks a listed constraint or blocks landing.
The tier0 and tier1 runs of `lymnet/peerengine`, `lymnet/peerservice`, `lymnet/farmwire` and `internal/peercli` passed on `farm:septim`.
F1, F2 and F5 to F8 rest on reading the code; none of them was reproduced by a run.

### [MEDIUM] SSH link records the destination host "invalid IP"

**Location:** `lymnet/peerservice/link.go:279`
**Issue:** `takeFrame` passes `open.dialled`, which is true for an SSH link this side opened, and `open.remote` is then the zero address.
`Offer.WithHost` forms `ssh://<user>@invalid IP:<port>` from it, and `RecordPeerWord` stores that.

### [MEDIUM] Block verdict can be lost on an SSH link

**Location:** `lymnet/peerservice/sshlink.go:198`
**Issue:** `endLink` sends the blocked verdict and closes at once, and `Close` kills the `ssh` process before it is known to have forwarded the frame.
D8 says a machine linked over SSH is told over the open link, and the blocker then dials it no more.

### [MEDIUM] No meeting-test row for a blocked machine under a new name

**Location:** `lymnet/peerservice/meeting_integration_test.go:859`
**Issue:** The record rows of `TestLearningAPeerFollowsItsProvenKey` cover a blocked node under a new name, but the two-service flow the acceptance criterion names does not.

### [MEDIUM] Way forward names a flag that does not exist

**Location:** `internal/gatecli/farmssh.go:377`
**Issue:** The verb's flags are `--send`, `--farm-for`, `--slots`, `--trust-orch`, `--own-user` and `--ssh`.
The line came with this diff.

### [LOW] A failed rename strands the peer's key

**Location:** `lymnet/peerengine/learn.go:153`
**Issue:** `renamePeerKey` runs inside the record update ahead of `writePolicy`, so a write that fails leaves the record and the key files under different names.

### [LOW] Farm refusals narrow a farm-for-all role

**Location:** `lymnet/farmserve/peers.go:86`
**Issue:** The policy carries no `FarmAll`, so the refusals build a list from the policy's peers, and running that command sets `FarmAll` to false.

### [LOW] SSH link listed as tailnet

**Location:** `internal/peercli/list.go:656`
**Issue:** `Peer.SSHOnly` is false once the entry holds a node id, though the link now open runs over SSH and passes no run.

### [LOW] Stale feed clears the farm's destination on its sender

**Location:** `lymnet/peerservice/exchange.go:434`
**Issue:** `refresh` clears the status on a stale feed, `hostAddress` then returns nothing, and the receiver that did not dial records a word with a user and no host as no destination.
D4 asks that a stale feed keeps what is known.

### [LOW] Gate-farm rule worded two ways

**Location:** `pattern/PATTERN-gate-farm.md:8`
**Issue:** The entry and its background state the same rule in different words.

### [NIT] Leftover offer wording

**Location:** `docs/gate-farm.md:60`
**Issue:** The line and `pattern/PATTERN-network-module.md:41` still use the removed concept.

### [NIT] Typo in the sandbox exclusion reason

**Location:** `cmd/lym/sandbox_coverage_test.go:68`
**Issue:** `rewritethe` lacks a space.

### [NIT] Test names still say approved

**Location:** `lymnet/peerengine/peerengine_test.go:179`
**Issue:** No approval exists any more.

## Rejected

- code-scope 1, the `//lym:only` markers changed from `webster webster-fix` to `weave`: `main` already carries the same two lines, so the landed tree takes them either way; why the commit made the change is unverified.
- code-correctness F4, a peer's destination and mode recorded unchecked: `SSHCommand` puts the destination after `--`, placement takes only a farm-user destination, and the decision record accepts what a joined machine of the operator's tailnet can name.
