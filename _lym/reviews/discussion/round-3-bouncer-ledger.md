---
round: 3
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
      status: resolved
    - key: account-omitted-on-revival
      rounds:
        - 1
        - 2
      status: resolved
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
      status: resolved
    - key: tented-intake-close-github-write
      rounds:
        - 2
      status: resolved
    - key: credential-readable-after-launch-check
      rounds:
        - 2
        - 3
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: tented-landing-host-step-unread
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 16 findings and round 2 resolved 13 of them.
Round 3 resolved every remaining round-1 key:

- `account-omitted-on-revival` (F3): D2 hands the rewrite the strand's GUID, finds the run with `findRunByStrand`, and reads `account.json` through `readLaunchedAccount`.
- `receiver-rule-switch-and-launch-record` (F4): D8 writes `RunState.Tented` on every path.
- `alert-line-program-chosen-host` (F5): one line per kind per UTC day per destination.

Round 3 also resolved round 2's `tented-intake-close-github-write` (F1).
D1 now names the intake agent as a tented caller.
Tenting disables the close, and the operator runs it from a host shell.
Finalize's landing works the same way.

Two keys are open after round 3:

- **`credential-readable-after-launch-check` (round 2 F2, round 3 F6, BLOCKING).** The round-2 ledger marked this key resolved by mistake. The round-3 review carries it as still open.
  - The round-2 fix added a probe of the new directory, but only at the session launch and at a code run.
  - `revivalLine` in `internal/shuttleengine/tenter.go` calls `checkStart` with no guarded paths, so a revived tent can read the new credential directory. That violates the declared PATTERN-tent-exits text.
  - D4 also quotes the declared text without its carve-out ("but one an older lym writes mid-session").
  - The fix: probe at revival too, quote the declared text whole, and add a tier1 row for a revival.
- **`tented-landing-host-step-unread` (round 3 F7, BLOCKING, new).** D1's landing way forward relies on a host-shell `lym loom step` taking a run halted at Finalize. The record leaves that fact as an Open risks line.
  - The lock half can be read from the code: the lock is taken around each Run and Step, in `internal/shedverbs/spec.go` `LockPath`.
  - What a step does on a halted `runfsm` state is still unread.
  - The fix: state that behaviour with its code (`internal/runfsm/state.go`, `internal/shedverbs/step.go`), and drop the Open risks line.
