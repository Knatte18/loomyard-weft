---
round: 2
ledger:
    - key: red-first-overlay-routed-to-farm
      rounds:
        - 1
      status: resolved
    - key: runner-mode-word-declared-twice
      rounds:
        - 1
      status: resolved
    - key: bare-config-key-names-in-gatecli-doc
      rounds:
        - 1
      status: resolved
    - key: refused-farm-redial-warns-every-time
      rounds:
        - 1
      status: resolved
    - key: test-stand-ins-for-repo-modules
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: oversized-run-request-no-fallback
      rounds:
        - 1
      status: resolved
    - key: status-up-for-other-protocol-farm
      rounds:
        - 1
      status: resolved
    - key: raw-git-pin-widened-without-trailer
      rounds:
        - 1
      status: resolved
    - key: untested-exclude-patterns-end-to-end
      rounds:
        - 1
      status: resolved
    - key: untested-runner-guard-settings
      rounds:
        - 1
      status: resolved
    - key: untested-server-cleanup-on-lost-connection
      rounds:
        - 1
      status: resolved
    - key: untested-listener-replacement-drain
      rounds:
        - 1
      status: resolved
    - key: untested-farm-attempt-outcomes
      rounds:
        - 1
      status: resolved
    - key: untested-lease-request-carry-and-hooks
      rounds:
        - 1
      status: resolved
    - key: farm-lost-during-upload-recorded-no-verdict
      rounds:
        - 1
      status: resolved
    - key: empty-run-end-drops-buffered-output
      rounds:
        - 1
      status: resolved
    - key: farm-wait-reported-as-local-slot-wait
      rounds:
        - 1
      status: resolved
    - key: started-hook-fires-twice-on-fallback
      rounds:
        - 1
      status: resolved
    - key: modified-stamp-ignores-global-excludes
      rounds:
        - 1
      status: resolved
    - key: exclude-precedence-inverted-on-farm
      rounds:
        - 1
      status: resolved
    - key: symlinked-tracked-directory-breaks-unpack
      rounds:
        - 1
      status: resolved
    - key: rerun-slot-wait-unrecorded
      rounds:
        - 1
      status: resolved
    - key: stale-farm-listen-help
      rounds:
        - 1
      status: resolved
    - key: gate-slot-background-omits-farm-lease
      rounds:
        - 1
      status: resolved
    - key: crash-signal-exit-code-rule-duplicated
      rounds:
        - 1
      status: resolved
    - key: untested-failing-tree-send
      rounds:
        - 1
      status: resolved
    - key: untested-symlink-and-mode-unpack
      rounds:
        - 1
      status: resolved
    - key: untested-smaller-behaviours
      rounds:
        - 1
      status: resolved
    - key: non-discriminating-status-and-rerun-assertions
      rounds:
        - 1
      status: resolved
---
## Round 1

The blocking findings were the farm routing of red-first runs, three repository-rule breaches
(a twice-declared constant, bare config key names, a repeating Warn) and the hand-written test stand-ins.
The rest were behaviour defects on the farm path, test coverage gaps and stale text.

## Round 2

The review reports everything resolved but the test stand-ins.
That key stays open at BLOCKING, now classed `design` instead of `decision`:
the parent ruled it in scope, and the fixer report gave it no disposition.
The fakes remain in `gatecli`, `farmlisten` and `farmserve`, and the round's fixes added test rows over several of them.
The review leaves unverified whether the real server can produce some of the faked outcomes;
a case with no real route is to be tested in the package that owns the value it reads, or its row removed.
