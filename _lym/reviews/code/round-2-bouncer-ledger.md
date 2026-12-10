---
round: 2
ledger:
  - key: release-goahead-rules-cut
    rounds: [1]
    status: resolved
  - key: open-fork-rule-unreachable-after-cycle
    rounds: [1]
    status: resolved
  - key: summary-cut-table-incomplete
    rounds: [1]
    status: resolved
  - key: orch-rules-placement-unreachable
    rounds: [1]
    status: resolved
  - key: landing-count-overlaps-notices
    rounds: [1]
    status: resolved
---

Round 1 raised five findings: one BLOCKING scope, one MEDIUM design, and three lower-severity findings.
Round 2's fresh review found each one resolved and raised no new findings.

- release-goahead-rules-cut: the draft, queue-order and parked-only-on-operator's-word lines are back in orch-role.md word for word. Resolved.
- open-fork-rule-unreachable-after-cycle: the role-stop-forks.md list line now covers writing or resuming from an orch note that names an open fork. Resolved.
- summary-cut-table-incomplete: summary.md's Rules cut table gains the land_notice row and an accurate recipe-list reason. Resolved.
- orch-rules-placement-unreachable: the orch-rules placement bullet is restored in Notes and orch rules. Resolved.
- landing-count-overlaps-notices: the research row is relabelled "mail naming a landing" and its overlap is stated. Resolved.

The review noted two sub-BLOCKING observations and did not raise them: the sampler/hardener mention is dropped, and "same content" slightly overstates the Messaging rewording.
Neither is a ledger key.
