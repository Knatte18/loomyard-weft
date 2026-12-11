---
round: 2
ledger:
    - key: github-routes-publish-unbudgeted
      rounds:
        - 1
      status: resolved
    - key: anthropic-url-source-blocks
      rounds:
        - 1
      status: resolved
    - key: credential-move-takes-slack-state
      rounds:
        - 1
      status: resolved
    - key: program-sender-claim-bypass
      rounds:
        - 1
      status: resolved
    - key: code-run-account-from-env
      rounds:
        - 1
      status: resolved
    - key: area-token-files-readable
      rounds:
        - 1
      status: resolved
    - key: receiver-rule-switch-and-launch-record
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: account-omitted-on-revival
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: namespace-read-unpinned-and-failure
      rounds:
        - 1
      status: resolved
    - key: token-migration-stale-old-file
      rounds:
        - 1
      status: resolved
    - key: unmarked-process-github-reach
      rounds:
        - 1
      status: resolved
    - key: program-relayed-mail-channel
      rounds:
        - 1
      status: resolved
    - key: program-receiver-unjudged
      rounds:
        - 1
      status: resolved
    - key: acceptance-tiers-and-pattern-doc
      rounds:
        - 1
      status: resolved
    - key: support-log-contradicts-sender-rule
      rounds:
        - 1
      status: resolved
    - key: alert-line-program-chosen-host
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: tented-intake-close-github-write
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: credential-readable-after-launch-check
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 16 findings. Round 2 resolved 13 of them, including the namespace read, which closed on the fixer's rebuttal: it was named as an unobserved assumption, pinned by a tier1 test, and set to fail closed.

Three round 1 keys stay open:

- **`account-omitted-on-revival` (round 2 F3).** The round 1 fix added a revival bullet to D2, but `RevivalWrap` is installed once per reed engine and sees only the stored line. No run directory or account reaches it. The review's fix hands the rewrite the revived strand's GUID and looks up the run with shuttle's `findRunByStrand`.
- **`receiver-rule-switch-and-launch-record` (round 2 F4).** D8's revived-receiver `Tented` record depends on the same missing run directory, so a receiver revived without tenter after a tented launch still reads as tented.
- **`alert-line-program-chosen-host` (round 2 F5, LOW).** The dedupe works per budget and host, so the program can choose as many hosts as it likes and the number of alert lines has no bound. The fix caps the lines per destination per day.

Round 2 raised two new BLOCKING keys:

- **`tented-intake-close-github-write` (F1).** The tented intake agent's `lym board intake close`, and possibly Finalize's `lym loom land`, needs a GitHub write that D1 refuses.
- **`credential-readable-after-launch-check` (F2).** D4 probes only the token files that exist at launch. It leaves both a new-place file written later and an old-place cache written by an older binary readable, against the declared PATTERN-tent-exits text.
