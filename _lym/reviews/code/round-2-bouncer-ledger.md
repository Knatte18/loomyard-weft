---
round: 2
ledger:
    - key: read-probe-misses-unlistable-or-symlinked-credential-files
      rounds:
        - 1
      status: resolved
    - key: credential-dir-placement-breaks-lym-files-pattern
      rounds:
        - 1
      status: resolved
    - key: area-git-credential-helper-reads-token-in-tent
      rounds:
        - 1
      status: resolved
    - key: tented-refusal-names-missing-network-doc
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: revival-criterion-not-driven-through-revivalwrap
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: relative-credential-paths-reach-probe
      rounds:
        - 1
      status: resolved
    - key: symlinked-old-place-tokens-not-moved-or-probed
      rounds:
        - 1
      status: resolved
    - key: migration-rename-fails-across-filesystems
      rounds:
        - 1
      status: resolved
    - key: summary-says-token-cache-logs-failed-move
      rounds:
        - 1
      status: resolved
    - key: summary-blast-radius-too-narrow
      rounds:
        - 1
      status: resolved
    - key: old-place-listing-denied-inside-closed-area
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised ten findings.
Round 2 resolved eight of them:
- the read probe now follows linked roots and probes the area token;
- the credential directory moved under the state directory, following PATTERN-lym-files;
- the git credential helper returns nothing inside a tent;
- relative credential paths are made absolute;
- linked old-place entries are handled;
- a cross-filesystem move falls back to a copy;
- the change description's two wording errors are fixed.

Two decision-class MEDIUM findings remain open and wait on the run's parent:
- the missing `docs/tenter-network.md` that the tented refusal names;
- the revival test, which drives `revivalLine` rather than `RevivalWrap`.

Round 2 raised one new BLOCKING design finding.
Inside a closed area, lym's config directory (the old place) cannot be listed.
So `oldPlaceTokenNames`, and through it `resolveTentCredentials`, fails before the area token probe runs, and every tented start in the area is refused.
I marked its fix `mechanical` because the finding text spells out the result in full:
- on `fs.ErrPermission`, fall back to the two fixed token names;
- skip the migration when the first listing is denied;
- update the doc comments and the two named tests.
