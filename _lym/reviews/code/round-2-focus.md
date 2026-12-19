---
round: 2
focus:
  - "lymnet/peerengine/record.go Approve, with internal/peercli/approve.go hubChoices, hubPackages and approvalText: on a change of an approved peer that admits a previously declined hub, do the recorded OS packages, the packages named in the confirm text and the remaining declined list agree, and does a test row in internal/peercli/cli_test.go fail without that behaviour?"
  - "pattern/PATTERN-cli-cobra.md, section Package naming, against internal/versioncli/version.go imports: does the deviation list describe the module as the tree has it?"
  - "internal/peercli/approve.go runApprove and slotCapacity, with internal/peercli/verbs.go approvedResult: what does an approval do when the live-hub read fails, with and without --slots, and is the result output consistent in each case?"
  - "internal/peercli/approve.go subjectOf, against the offer-machine check in lymnet/peerengine: is a token from a machine other than the named peer handled before any question is asked, with a way forward that works?"
  - "internal/peercli/cli_test.go TestPeerVerbs: is each slot capacity source (retired farm.slots, largest gate.slots of the live hubs, hardware-thread count) reached by a row, and is a re-approve that would leave the peer with no hub either covered or shown to be unreachable?"
  - "The approve Long help in internal/peercli/cli.go, docs/gate-farm.md, internal/peercli/doc.go and the warning in internal/gateslot/config.go retiredFarmSlots: do they state the slot capacity sources and the retired count as the code behaves?"
---

Round 1 did not converge. These entries point the next fresh review at the areas the fixes are expected to change.
