---
round: 2
ledger:
    - key: end-relaunch-trusts-tent-written-pane-id
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: start-spec-run-flags-unbounded
      rounds:
        - 1
      status: resolved
    - key: identity-record-directory-unguarded
      rounds:
        - 1
      status: resolved
    - key: identity-record-no-key-or-freshness
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: brokered-launch-untented-without-tenter
      rounds:
        - 1
      status: resolved
    - key: code-run-canary-resolved-inside-tent
      rounds:
        - 1
      status: resolved
    - key: canaries-miss-routes-to-reed-socket
      rounds:
        - 1
      status: resolved
    - key: gated-run-not-expressible-in-request
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: run-wide-end-contradicts-task-scope
      rounds:
        - 1
      status: resolved
    - key: canary-probe-tool-facts-unpinned
      rounds:
        - 1
      status: resolved
    - key: attach-entry-points-undecided
      rounds:
        - 1
      status: resolved
    - key: in-tent-creel-daemon-takes-socket
      rounds:
        - 1
      status: resolved
    - key: acceptance-misses-relaunch-refusal-join
      rounds:
        - 1
      status: resolved
    - key: prompt-transport-and-runner-writes-unstated
      rounds:
        - 1
      status: resolved
    - key: orch-scope-reads-tent-writable-origin
      rounds:
        - 1
      status: resolved
    - key: old-binary-daemon-window
      rounds:
        - 1
      status: resolved
    - key: switch-off-overstated-for-marked-sessions
      rounds:
        - 1
      status: resolved
    - key: orch-loom-driver-start-no-request-form
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: prompt-directory-unguarded
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: connect-check-wrong-sites-revival-unguarded
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: other-existing-socket-grant-missed
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: join-loses-gate-verdict-output-set-superseded
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened 17 findings. In round 2, 14 of them are resolved and three are reopened at BLOCKING.

The three reopened findings:

- **Identity record:** it still has no key, and no lookup from a pane to its record. Reed rebinds it from a GUID that the tent can write in `reed.json`.
- **End and relaunch:** they still act on the tent-writable `reed.json`, through its paneId, the conflict repair, the reap of untracked panes and `Held`.
- **Gated kinds:** whether they can be rebuilt in a host runner from disk is still unresearched, and burler's start is untraced.

Round 2 also opened five new BLOCKING findings:

- The orch's loom driver start has no D5 request form (consistency).
- The prompt directory is not on D7's guarded list.
- D7's checks sit only in the host runner, and the revival and code-run check starts pass no guarded paths.
- A connect grant on another existing tmux socket, or on a server under a `TMUX_TMPDIR` that lym does not see, is missed.
- The join that replaces attach loses the gate verdict, the output-set match and the superseded-strand removal.

The thread running through all of these is the same as in round 1: the broker and the check still rest on state a tent can write, or on check sites a tent can route around.
