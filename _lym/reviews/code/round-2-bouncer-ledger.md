---
round: 2
ledger:
  - key: batten-run-starts-beam-dobby-not-driver
    rounds: [1]
    status: resolved
  - key: dobby-reading-uses-parent-not-driver
    rounds: [1]
    status: resolved
  - key: released-run-settings-groups-by-parent
    rounds: [1]
    status: resolved
  - key: adopt-subject-names-root-driven-beam
    rounds: [1]
    status: resolved
  - key: beam-await-start-dobby-noop-root-driven
    rounds: [1]
    status: resolved
  - key: beam-await-notice-names-refused-start
    rounds: [1]
    status: resolved
  - key: describer-skips-root-driven-beams
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: adopt-standing-move-misses-member-runs
    rounds: [1]
    status: resolved
  - key: settle-owner-write-string-compare
    rounds: [1]
    status: resolved
  - key: adopt-all-help-doc-stale
    rounds: [1]
    status: resolved
  - key: overview-beam-start-all-stale
    rounds: [1]
    status: resolved
  - key: record-lock-refusal-names-beam-orch
    rounds: [1]
    status: resolved
---

In round 1 the reviewer opened twelve findings.
Most were sites that resolved the parent where the decision needs the driver: batten bring-up, the dobby reading, the released-run settings, the adopt subject and the Beam-Await lifecycle and notices.
The rest were smaller items: adopt's standing move, an owner string compare and three stale doc strings.
Round 2 confirms every one of those resolved, except the describer.

The describer key stays open.
No dobby rewrites a root-driven beam's change description.
Widening `dobbyParentRuns` to the driven runs also makes a nested self-driven driver count a root-driven beam's member landings into its own `LandedSinceDescribe` (`internal/dobbyengine/tidy.go:219`).
That second part is the reason for the judge's relabel from scope to design.
The key is `design-wrong` because closing it needs a choice:

- Attribute each landing to the beam it landed into, and keep the describer to the dobby's own beam.
- Or run the describer per beam, which adds new seams.

Either way, the stale Beam-Await sentence in the `Two gaps` bullet of `_lym/landing/summary.md` goes.

The interrupted-entry notice's false "restarted" claim is a LOW wording note, recorded under the resolved Beam-Await keys and not tracked as a finding.
