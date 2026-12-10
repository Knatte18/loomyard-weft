---
round: 2
ledger:
  - key: lint-family-drops-crlf-overview-step
    rounds: [1]
    status: resolved
  - key: report-preamble-claims-git-process-saving
    rounds: [1]
    status: resolved
  - key: d11-decision-numbers-vs-tooling-names-rule
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: dead-forgeraddlerun-counted-in-builder-cap
    rounds: [1]
    status: resolved
  - key: dead-ownerverdict-reexports
    rounds: [1]
    status: resolved
  - key: change-description-claims-not-borne-out
    rounds: [1]
    status: resolved
  - key: wiring-pairhub-doc-misstates-own-copy-steps
    rounds: [1]
    status: resolved
  - key: await-file-header-stale
    rounds: [1]
    status: resolved
  - key: lym-shuttle-claude-literal-beside-constant
    rounds: [1]
    status: resolved
  - key: pusher-registration-duplicates-pair-hub-shape
    rounds: [1]
    status: resolved
  - key: unrequested-smoke-renames-and-rewording
    rounds: [1]
    status: resolved
---

Round 1 raised 11 findings.
Round 2's review marks ten of them resolved, round 1's F1, F2 and F4 to F11, and each prior answer says what in the diff settles it.
That includes the BLOCKING `lym-shuttle-claude-literal-beside-constant`, which round 1 relabelled under `PATTERN-code-conventions`.

One key is still open: `d11-decision-numbers-vs-tooling-names-rule`, which is round 2's F1.
It is a `decision` finding for the run's parent.
The parent has to choose between naming D1 to D10 in the change description and keeping to the rubric's tooling-names rule.
No added entry in the decision record has ruled on it yet.
Its fix changes a decision, so it stays `design-wrong`.

Round 2 raised no new keys.
The observations it lists below the findings are not findings, so the ledger does not track them.
