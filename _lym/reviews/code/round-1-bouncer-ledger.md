---
round: 1
ledger:
  - key: opened-session-account-not-resolved
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: code-run-lookup-by-strand-name-stale-record
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: account-dir-refusal-names-claude-verb
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: absent-run-json-counted-unreadable
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: next-tent-account-refreshes-usage
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: doc-placeholder-list-omits-account-dir
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tentingchanged-bare-enginefor-error
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: landing-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: coderunconfinement-garbled-doc-line
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: register-verb-literal
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round. The one gating finding is that sessions opened with `lym shuttle open` keep their account only in `.lym/shuttle-open/<token>/account.json` and write no run.json, so revival and code-run account resolution fall back to the fresh-launch account (design, MEDIUM; its fix changes `Runner.Open`'s record contract, so it needs fresh review). A MEDIUM decision asks the parent to choose between the Goal's GUID + `FindRun` route and a hardened strand-name lookup that skips stale running records. The usage-refresh side effect of `NextTentAccount` asks for an interface change to `launchConfigDir`, so it is also marked design-wrong. The rest are local wording, error-wrapping, doc and constant fixes the finding text already fixes.
