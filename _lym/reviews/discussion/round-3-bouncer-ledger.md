---
round: 3
ledger:
  - key: drift-recapture-refused-by-precondition
    rounds: [1, 2, 3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: parked-state-order-act-and-resume
    rounds: [1, 2, 3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: goto-refuses-parked-run
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: park-mark-and-record-survive-goto
    rounds: [1]
    status: resolved
  - key: dependency-await-reentry-repeats-steps
    rounds: [1]
    status: resolved
  - key: over-cap-stuck-no-way-forward
    rounds: [1]
    status: resolved
  - key: snapshot-yield-premise-and-bound
    rounds: [1]
    status: resolved
  - key: park-mark-commit-repeat-and-order
    rounds: [1]
    status: resolved
  - key: amendment-route-edge-and-bound
    rounds: [1]
    status: resolved
  - key: go-recorded-entry-by-label
    rounds: [1]
    status: resolved
  - key: cardless-entry-and-gate-coverage-unchecked
    rounds: [1]
    status: resolved
  - key: readrun-park-mark-without-pair
    rounds: [1]
    status: resolved
  - key: ahead-of-lost-in-board-writes
    rounds: [1]
    status: resolved
  - key: wait-path-aligned-tip-unset
    rounds: [1]
    status: resolved
  - key: dependency-await-merge-reuse-ambiguous
    rounds: [1]
    status: resolved
  - key: plan-ahead-record-yaml-unknown-keys
    rounds: [1]
    status: resolved
  - key: new-stuck-list-and-criteria
    rounds: [1]
    status: resolved
  - key: acceptance-criteria-gaps
    rounds: [1]
    status: resolved
  - key: new-settings-defaults-missing
    rounds: [1]
    status: resolved
  - key: parked-term-collides-with-parked-driver
    rounds: [1]
    status: resolved
  - key: wait-ignores-later-added-dependency
    rounds: [1]
    status: resolved
  - key: not-for-now-bound-unsettled
    rounds: [1]
    status: resolved
  - key: resume-step-wrong-for-ahead-await
    rounds: [1]
    status: resolved
  - key: stale-snapshot-inputs-after-wait-merge
    rounds: [1]
    status: resolved
  - key: dobby-view-waiting-list-sentence
    rounds: [1]
    status: resolved
  - key: parked-run-count-unbounded
    rounds: [1, 2]
    status: resolved
  - key: owned-elsewhere-exemption-source
    rounds: [1]
    status: resolved
---

Round 3 has three open keys, all BLOCKING design.

- `parked-state-order-act-and-resume`: the resume channel now exists,
  but the dobby still judges the resumed run `Parked` until the row clears the mark,
  so it ends what it started, counts no slot and can run into batten's respawn limit.
- `drift-recapture-refused-by-precondition`: the in-process path is handled,
  but the detached capture child still takes the local-parent merge base as its branch point,
  and the resulting Stuck names drift verbs refused at that row.
- `goto-refuses-parked-run`: new. The record offers goto out of a park, and `shedengine.Goto` refuses a running run.

`parked-run-count-unbounded` closed this round.

The review lists further items below its incremental bar, none of them findings:
the yield outliving batten's respawn limit, the refused goto to Plan-Burler-Review,
the added entry's still-owed Open risks and support-log edits, a dependency added after the merged tip mark,
the hand-run `--resume-parked` admission, the diverged-parent way forward,
and Ahead-Check not reading `beam.plan_ahead`.
