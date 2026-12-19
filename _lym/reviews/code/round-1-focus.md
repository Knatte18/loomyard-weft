---
round: 1
focus:
  - "internal/peercli/approve.go `subjectOf`, change of an approved peer: the Offer is rebuilt from the record's entry. Read lymnet `peerengine.PairingCode` and `Approve` and settle whether the code shown matches what the other machine shows, and whether `Approve` with no Token and Pending false records the chosen hubs, slots, declined set and farm-user effects as intended."
  - "`--offer` token and re-approve paths: now that they go through the same flow, check revocation on a changed public key, release-key pinning (`pins`, `release_note`, the approval text) and hub packages against what `peerengine.Approve` actually does for each form."
  - "`slotCapacity` with `liveHubs` (link.go) and `gateslot.retiredFarmSlots`: can a source silently fall through to a smaller figure (a hub skipped because its config does not read, a machine file that no live hub loads, a non-integer value), and does the shown source name what was really used, against the record's decision?"
  - "`admittedHubs`, `hubChoices`, `chosenHubs`: does the empty answer match the decision's rule on declined hubs in the offered, revoked and record-only cases, and can any `--hubs` value or answer still leave a peer with no usable hub?"
  - "`runApprove` order of refusals and questions: the off-terminal refusal and its named flags against the decision, and what a closed stdin or answers typed ahead through the shared reader do at the hub and slot questions."
  - "internal/peercli/cli_test.go rows: do they prove each item of the Change section (every approve form asks for the yes, the default slot sources, the refusals), and did any earlier assertion get weaker?"
  - "Prose that describes approval or slots outside the touched hunks (help texts, docs/gate-farm.md, package doc.go files, PATTERN files, sandbox suites): does any still say an approval asks nothing, caps at 1 or takes no hub, and does the new text on `default_slots` and `lym version` agree with the code?"
---

Seed pass only: these point at where the diff changes behaviour that reaches into `lymnet/peerengine` or depends on state outside the diff.
None of them states a finding.
