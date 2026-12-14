---
round: 3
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
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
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
All were resolved by round 2.

Round 2 raised four BLOCKING findings.
Round 3 reports three of them resolved: the release stored at migration and the second holder of it (cards 4 and 5), the hand-written plugin record (card 2), and the exceptions of `PATTERN-lym-release` (card 8).

The fourth stays open in part.
A lease to a farm of another build is now refused once `BuildDown` is recorded.
A lease relayed after the farm is held and before `hub.update` records the cause still waits with no answer.
Card 2 is done, so the proposed fix is a follow-up card on `internal/farmlisten#hub.provision`.

The round 3 review also lists, as not raised, defects below BLOCKING that are new or on unchanged lines.
They are no findings and hold no ledger key:
a second holder of the pending release staying refused if the pending update is given up (card 4);
card 5's step 6 expecting no offer to the first receiver after the repin;
no stated bound on `lym farm refuse-release` and no check that the installed file is the stored release's `lym` (card 6);
a cut between the two renames of `releaseStore.store` leaving no fallback (card 4);
and the script constant in `internal/gatecli/pair.go` nearing the file-length cap (card 6).
