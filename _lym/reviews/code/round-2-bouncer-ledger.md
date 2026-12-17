---
round: 2
ledger:
    - key: triage-write-list-restates-rules
      rounds: [1]
      status: resolved
    - key: single-triage-instruction-unrecorded
      rounds: [1, 2]
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: recurring-filing-drops-motif-reason
      rounds: [1]
      status: resolved
    - key: relabel-bypasses-motif-reason
      rounds: [1]
      status: resolved
    - key: run-agent-refusal-offers-denied-write
      rounds: [1]
      status: resolved
    - key: start-refusals-offer-refused-upsert
      rounds: [1]
      status: resolved
    - key: shared-section-gives-triage-agent-refused-writes
      rounds: [1]
      status: resolved
    - key: intake-agent-can-set-motif-reason
      rounds: [1]
      status: resolved
    - key: run-agent-can-clear-motif-reason
      rounds: [1]
      status: resolved
    - key: readonly-allowlist-lacks-entry-types
      rounds: [1]
      status: resolved
    - key: overview-and-dobby-doc-old-triage-rules
      rounds: [1]
      status: resolved
    - key: skill-and-profiles-help-restate-rules
      rounds: [1]
      status: resolved
    - key: pattern-background-lacks-new-carrier
      rounds: [1]
      status: resolved
    - key: scopechanged-comment-lacks-motifreason
      rounds: [1]
      status: resolved
---
Round 1 raised 14 findings: the triage write list (BLOCKING), and gaps where the new `motif_reason` refusal and the rule set had not reached every writer, message and text.

Round 2 reports 13 of them resolved.
The one still open is the single triage instruction, its verb, its `PATTERN.md` line and the shared job texts rule, which trace to no goal point.
The review reports that the arbiter ruled to keep them and the code matches.
No added entry records it, so `ly:orch` decides whether the ruling settles it or an entry is added.
No fixer work follows from it.

Seen in round 2 and not raised as findings:

- `internal/boardengine/arrasrelease.go#checkArrasReleases` offers an upsert that `checkMotifReasons` refuses for a bug or enhancement task.
- `checkMotifReasons` judges the labels the write leaves, so dropping the bug or enhancement label and moving to motif in one write needs no reason outside the triage strand.
- The run-agent refusal in `internal/boardengine/motifreason.go` says only the operator or an orch gives a `motif_reason`, which overstates the restriction the code applies.
