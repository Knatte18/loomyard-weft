---
round: 2
ledger:
  - key: opened-session-account-not-resolved
    rounds: [1]
    status: resolved
  - key: code-run-lookup-by-strand-name-stale-record
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: account-dir-refusal-names-claude-verb
    rounds: [1]
    status: resolved
  - key: absent-run-json-counted-unreadable
    rounds: [1]
    status: resolved
  - key: next-tent-account-refreshes-usage
    rounds: [1]
    status: resolved
  - key: doc-placeholder-list-omits-account-dir
    rounds: [1]
    status: resolved
  - key: tentingchanged-bare-enginefor-error
    rounds: [1]
    status: resolved
  - key: landing-blast-radius-too-narrow
    rounds: [1]
    status: resolved
  - key: coderunconfinement-garbled-doc-line
    rounds: [1]
    status: resolved
  - key: register-verb-literal
    rounds: [1]
    status: resolved
---

Round 1 raised ten findings. By round 2 the round-1 fixes resolved nine of them. Opened sessions now write `strand.json`, and revival resolves through `LaunchedTentAccount`. `NextTentAccount` no longer refreshes usage. The local wording, error-wrapping, doc and constant fixes all landed.

The one key still open is the code-run account lookup. The arbiter's ruling `arbiter-r1-07d47a` chose the GUID route: `reedengine.LoadState`, then `findRunByStrand`, then an opened-session match by `StrandGUID`, with `findRunningRunByStrandName` dropped. HEAD still looks the run up by strand name, so a stale `running` record under a reused role name can still win. Its class moved from `decision` to `design` because the ruling settled the choice. It stays design-wrong because the fix changes the lookup contract and needs fresh review.
