---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-cli-cobra.md#Package naming
    summary: internal/versioncli is a <module>cli with no versionengine, calling buildvcs, buildinfo, netstate and lymrelease directly, and the PATTERN-cli-cobra Package naming deviation list does not name it
    fix: "In pattern/PATTERN-cli-cobra.md, under `### Package naming`, add one bullet to the Deviations list after the `sandboxcli` bullet, reading: - `versioncli` calls the functions of `buildvcs`, `buildinfo`, `netstate` and `lymrelease`, with no engine package of its own. The import list it names is the one in internal/versioncli/version.go."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/record.go#Approve
    summary: a change of an approved peer now lists its declined hubs as choices, but picking one admits it with no OS packages, since Approve's change branch copies packages only from the accepted hubs and withDeclinedHubs then drops the declined entry that held them; the approval text shows the hub's packages as none
    fix: "In lymnet/peerengine/record.go `Approve`, in the `else` branch (no offer) of the package copy loop over `hubs`, when the origin is not in `peer.Hubs`, take `Packages` from the `peer.Declined` entry with the same origin. In internal/peercli/approve.go, make `hubPackages` also fall back to the peer's declined hubs: pass the record's `Declined` list for the peer (from `record.Peers[index].Declined`, read in `runApprove` as `hubChoices` does) through `approvalText` into `hubPackages`, and look the origin up there after `held`. In internal/peercli/cli_test.go, extend the subtest \"an approval with no --hubs or --slots asks for both, and a re-approve shows the code and offers the slot capacity\" with one more re-approve answering hub \"2\" (the declined peerHub, declined with packages [git]) and assert that the record's admitted peerHub carries packages [git] and the confirm text names `git` for it. Unverified: that the new assertion fails with the peerengine change reverted."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/peercli/cli_test.go#TestPeerVerbs
    summary: no row proves the middle slot source, the largest gate.slots of the live hubs with no retired count, which the decision and the Goal's prove-each item ask for; the slotCapacity `slots > 0` branch is never reached
    fix: "In the subtest \"an approval with no --hubs or --slots asks for both, and a re-approve shows the code and offers the slot capacity\" of internal/peercli/cli_test.go, add a re-approve with `neve.d.liveHubs` returning `[]linkedHub{{Slots: 6}, {Slots: 3}}` and an empty slot answer, asserting the slot question reads exactly \"Slots: septim's runs may take at most 6 at once, from the largest gate.slots of this machine's live hubs.\\n\" and the record's slots are 6."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/peercli/cli_test.go#TestPeerVerbs
    summary: the Goal's re-approve that would leave a peer with no hub has no row; AnOfferOfNoHubAndNoHubs covers a first approval of a pending offer with no hubs, not a change of an approved peer whose empty answer takes no default
    fix: "In internal/peercli/cli_test.go, in the change-path subtest, add a re-approve of a peer whose record holds declined hubs and no accepted hub, answering the hub list with an empty line, and assert a non-zero exit whose output names \"with no hub to run work for; way forward: name the hubs to admit with --hubs\" and a record unchanged by the call. Unverified: which verb sequence leaves an approved peer with declined hubs only, since every approve refuses an empty hub set; when none does, the change branch's empty-default refusal is unreachable, and the fix is instead to leave the row out and say so in internal/peercli/doc.go's approve paragraph."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/peercli/approve.go#runApprove
    summary: slotCapacity runs even when --slots is given, so a live-hub read error refuses an approval that needs no capacity, with the way forward to pass --slots that the command line already holds
    fix: "In internal/peercli/approve.go `runApprove`, refuse on a `slotCapacity` error only when `!request.slotsGiven`. When `--slots` is given and the read fails, go on with capacity 0, and in internal/peercli/verbs.go `approvedResult` leave `default_slots` out of the result when capacity is 0."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/peercli/approve.go#subjectOf
    summary: a token from another machine than the named peer is refused only inside Approve's checkOffer, after the hub question, the slot question and the yes, and meanwhile heldHubs and hubChoices read the other machine's record entry
    fix: "In internal/peercli/approve.go `subjectOf`, in the token branch after `peerengine.ReadOffer`, return a refusal when `offer.Machine != request.peer`, with the same way forward `checkOffer` gives: approve it under the name offer.Machine, or run a fresh `lym peer offer <this machine>` on the peer."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/peercli/cli.go#Command
    summary: the approve Long help names only two slot capacity sources and leaves out the hardware-thread count slotCapacity takes with no live hub, which docs/gate-farm.md and the package doc state
    fix: "In internal/peercli/cli.go, in the approve command's `Long`, after \"else the largest gate.slots of its live hubs\" add \", else two per 16 hardware threads\", keeping the help under the clitree byte cap."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/config.go#retiredFarmSlots
    summary: a machine file farm.slots that is no integer of 1 or more still gets the warning that an approval with no --slots offers this count, while the function returns 0 and the approval offers another figure
    fix: "In internal/gateslot/config.go `retiredFarmSlots`, decode the count before the warning, and leave the clause \", and only an approval with no --slots offers this count\" out of the warning when the decode fails or the count is below 1."
---

### [BLOCKING] versioncli missing from the PATTERN-cli-cobra deviation list

**Location:** pattern/PATTERN-cli-cobra.md, `### Package naming`

**Issue:** The rule says `<module>cli` imports `<module>engine`, and the section lists every module that departs from that, among them `machinecli`, `sandboxcli` and `cleanupcli`, each with "no engine package of its own".
The new `internal/versioncli` has no engine package and calls `buildvcs`, `buildinfo`, `netstate` and `lymrelease` (internal/versioncli/version.go imports).
The diff adds the module without its deviation entry, so the constraint document no longer describes the tree.

### [MEDIUM] Re-admitting a declined hub on a change loses its packages

**Location:** lymnet/peerengine/record.go `Approve`, with internal/peercli/approve.go `hubChoices` and `hubPackages`

**Issue:** For a change of an approved peer, `hubChoices` now lists the peer's declined hubs, inviting the operator to pick one.
`Approve`'s no-offer branch copies packages only from `peer.Hubs`, so the picked hub is recorded with none, and `withDeclinedHubs` removes the declined entry that held them.
`hubPackages` reads only `offer.Hubs`, which is empty for a change, and the accepted hubs, so the confirm text shows `none` for that hub.
The approved package set that the peer's setup installs then lacks that hub's OS packages.

### [LOW] No row for the gate.slots slot source

**Location:** internal/peercli/cli_test.go, the new change-path subtest

**Issue:** The rows reach the thread default (no live hub) and the retired count (8 over `{Slots: 6}, {Slots: 3, RetiredFarmSlots: 8}`).
The decision's middle source, the largest `gate.slots`, is never reached, and the Goal asks for rows proving each item.

### [LOW] No row for a re-approve that would leave the peer with no hub

**Location:** internal/peercli/cli_test.go, the refusal table and the change-path subtest

**Issue:** The Goal names this refusal for a re-approve.
The one no-hub row, `AnOfferOfNoHubAndNoHubs`, refuses a first approval of a pending offer with no hubs, through the `len(candidates) == 0` branch.
The change branch, where an empty answer takes an empty default, has no row.

### [LOW] A live-hub read error refuses an approve that already names --slots

**Location:** internal/peercli/approve.go `runApprove`

**Issue:** `slotCapacity(d)` runs on every form, and its error refuses with "way forward: pass --slots with the cap" even when `--slots` was passed.

### [LOW] A token from another machine is refused only after every question

**Location:** internal/peercli/approve.go `subjectOf`

**Issue:** The token branch returns the offer without checking `offer.Machine` against the named peer.
The operator is asked which hubs to admit, which slots to take and for the yes, with `heldHubs` and `hubChoices` reading the offering machine's record entry, before `checkOffer` in `Approve` refuses.
Nothing is written, but the questions are asked about the wrong peer.

### [LOW] The approve help omits the hardware-thread source

**Location:** internal/peercli/cli.go, the approve `Long`

**Issue:** The help reads "the retired gate.farm.slots a machine file still sets, else the largest gate.slots of its live hubs" and stops there.
`slotCapacity` falls back to `farmserve.DefaultSlots`, and docs/gate-farm.md and internal/peercli/doc.go both name that fallback.

### [NIT] The retired-slots warning promises a count it does not return

**Location:** internal/gateslot/config.go `retiredFarmSlots`

**Issue:** The warning fires before the decode, so a non-integer or non-positive `farm.slots` is announced as the count an approval offers, while the function returns 0.

## Rejected

- Off-terminal refusal of an `--offer` approval that names both `--hubs` and `--slots`: the Goal asks every approve, first and re-approve alike, to show the code and ask for the yes, so a refusal with no terminal is the asked-for behaviour.
- Merge danger `two-way`: the diff changes no record or board format, no config meaning, deletes nothing and pushes nothing. The `default_slots` output value changes, but that is verb output, not a record another binary reads.
- The pairing code on a change of an approved peer: `PairingCode` reads only each offer's machine, public key and release key, and the record entry holds the peer's machine and public key. The test pins that the re-approve code equals the first approval's.
