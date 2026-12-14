---
round: 2
ledger:
    - key: start-script-version-mismatch-refuses-release
      rounds:
        - 1
      status: resolved
    - key: update-refusal-lift-test-unlisted
      rounds:
        - 1
      status: resolved
    - key: updater-swap-exits-unstated
      rounds:
        - 1
      status: resolved
    - key: update-test-waits-for-kept-previous
      rounds:
        - 1
      status: resolved
    - key: joinhub-own-key-receivers-never-install
      rounds:
        - 1
      status: resolved
    - key: start-script-rig-refuse-mode-wrong-dir
      rounds:
        - 1
      status: resolved
    - key: build-down-exemption-undecidable
      rounds:
        - 1
      status: resolved
    - key: empty-farm-binary-nil-release-unstated
      rounds:
        - 1
      status: resolved
    - key: refuse-mode-unrunnable-false-way-forward
      rounds:
        - 1
      status: resolved
    - key: farm-release-records-pin-repin-lock
      rounds:
        - 1
      status: resolved
    - key: stale-update-doc-comments
      rounds:
        - 1
      status: resolved
    - key: farmwire-doc-extends-rewrite
      rounds:
        - 1
      status: resolved
    - key: cut-short-promotion-never-finished
      rounds:
        - 1
      status: resolved
    - key: no-pin-refusal-cause-has-no-source
      rounds:
        - 1
      status: resolved
    - key: fallback-runs-previous-without-record
      rounds:
        - 1
      status: resolved
    - key: widened-tier0-tests-no-estimate
      rounds:
        - 1
      status: resolved
    - key: acceptance-2-start-case-split
      rounds:
        - 1
      status: resolved
    - key: lease-to-other-build-farm-never-answered
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: migration-store-strands-held-listeners
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: releasekit-handwritten-plugins-record
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: lym-release-pattern-misses-unverified-exceptions
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 17 findings (2 BLOCKING, 8 MEDIUM, 7 LOW) on card 6's start script, the farm's install and records in cards 3 and 4, and card 2's listener report and test helper.
Round 2 reports all of them resolved, three through added entries that settle the parent rulings.

Round 2 raises four new BLOCKING findings, none a recurrence:
a lease to a farm of another build is never answered (card 2);
the release stored at migration is not offered to the other held listeners, and a second holder of it stays refused (cards 4 and 5);
`releasekit.RecordPlugin` hand-writes an outside record (card 2);
and the background file of `PATTERN-lym-release` names too few exceptions (card 8).
The last two sit on lines unchanged in round 2 and were raised because a constraint requires it.
